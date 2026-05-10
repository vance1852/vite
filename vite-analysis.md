# Vite 核心机制源码分析

基于 `packages/vite/src/` 目录源码，深入分析 Vite 的四大核心机制。

---

## 1. HMR 热更新完整链路

### 1.1 文件系统 Watcher 触发

当开发者修改一个 `.vue` 文件并保存时，Vite 通过 chokidar 文件监视器检测到文件变更，触发 `change` 事件。在 `server/index.ts` 中，watcher 的 `change` 事件被绑定到 `handleHMRUpdate` 函数：

```
watcher → 'change' event → handleHMRUpdate(type, file, server)
```

### 1.2 handleHMRUpdate — 入口处理（`server/hmr.ts:380`）

`handleHMRUpdate` 是 HMR 的服务端入口，其核心流程：

1. **特殊文件检测**：首先检查是否为配置文件（`vite.config.ts`）、配置依赖文件或环境变量文件（`.env`），如果是则直接重启服务器（`restartServerWithUrls`），不进行 HMR。

2. **客户端自身变更**：如果变更文件位于 `@vite/client` 目录内，发送 `full-reload` 消息。

3. **查找受影响模块**：通过 `ModuleGraph` 查找与该文件关联的模块节点：
   ```ts
   const mods = new Set(environment.moduleGraph.getModulesByFile(file))
   ```
   对于 `create` 类型的事件，还会加入之前解析失败的模块（`_hasResolveFailedErrorModules`）。

4. **插件 hotUpdate/handleHotUpdate 钩子**：按 `pre → normal → post` 顺序遍历插件的 `hotUpdate` 钩子（旧版为 `handleHotUpdate`），允许插件过滤或修改受影响的模块列表。

5. **分环境执行 HMR**：对每个 environment 调用 `hmr(environment)`。

### 1.3 updateModules — 决定刷新级别（`server/hmr.ts:642`）

`updateModules` 是 HMR 的核心决策函数：

1. **遍历受影响模块**，对每个模块调用 `propagateUpdate` 向上传播更新。

2. **propagateUpdate — HMR 边界判定**（`server/hmr.ts:768`）：
   
   传播算法沿 `importers`（谁导入了我）向上查找 HMR 接受边界：
   
   - **自接受模块**（`node.isSelfAccepting === true`）：模块自己调用了 `import.meta.hot.accept()`（无参数或回调形式），直接作为边界，不需要向上传播。
   - **部分接受**（`node.acceptedHmrExports` 非空）：模块通过 `import.meta.hot.acceptExports()` 声明部分导出可热更新，也作为边界。
   - **父模块接受**（`importer.acceptedHmrDeps.has(node)`）：父模块通过 `import.meta.hot.accept(['./dep'], callback)` 显式声明接受该依赖的更新，父模块成为边界。
   - **部分导出匹配**：如果 `node.acceptedHmrExports` 存在且 `importer` 从该模块导入的所有绑定都被接受，则无需继续传播。
   - **死路（Dead End）**：如果模块没有 `importers` 且不能自接受，返回 `true` 表示需要全页刷新。

3. **循环导入检测**（`isNodeWithinCircularImports`）：检查接受边界是否处于循环导入中。如果是，该边界的模块在循环内无法恢复执行顺序，需要全页刷新。

4. **决策输出**：
   - 如果 `hasDeadEnd` 为 `true` → 发送 **`full-reload`** 消息（页面级刷新）
   - 否则收集所有 `boundaries` → 发送 **`update`** 消息（模块级热替换）

5. **HTML 文件特殊处理**：HTML 文件变更始终触发全页刷新。

### 1.4 WebSocket 消息格式（`server/ws.ts`）

Vite 通过 `ws` 库创建 WebSocket 服务器。消息以 JSON 格式发送，主要类型：

**更新消息**（模块级热替换）：
```json
{
  "type": "update",
  "updates": [
    {
      "type": "js-update",         // 或 "css-update"
      "timestamp": 1699999999999,
      "path": "/src/App.vue",
      "acceptedPath": "/src/App.vue",
      "explicitImportRequired": false,
      "isWithinCircularImport": false,
      "firstInvalidatedBy": undefined
    }
  ]
}
```

**全页刷新消息**：
```json
{
  "type": "full-reload",
  "path": "*",                     // 或具体 HTML 路径
  "triggeredBy": "/absolute/path/to/file"
}
```

**其他消息类型**：
- `{ "type": "connected" }` — 连接成功
- `{ "type": "prune", "paths": [...] }` — 清理不再被引用的模块
- `{ "type": "error", "err": {...} }` — 编译错误
- `{ "type": "custom", "event": "...", "data": ... }` — 自定义事件
- `{ "type": "ping" }` — 心跳

发送机制（`ws.ts:376-393`）：消息通过 `normalizeHotChannel` 包装后，调用底层 `wss.clients.forEach(client => client.send(stringified))` 广播给所有连接的浏览器客户端。如果没有客户端连接且消息类型为 `error` 或 `full-reload`，消息会被缓冲（`bufferedMessage`），等下一个客户端连接时发送。

### 1.5 浏览器端处理（`client/client.ts`）

#### 连接建立

浏览器端通过 WebSocket 连接到 Vite 开发服务器：
```ts
new WebSocket(`${socketProtocol}://${socketHost}?token=${wsToken}`, 'vite-hmr')
```

#### 消息处理 — handleMessage（`client/client.ts:206`）

收到 WebSocket 消息后，通过 `createHMRHandler` 创建的队列处理器（保证消息顺序执行）分发处理：

- **`update`** 消息：
  - 对 `js-update`：调用 `hmrClient.queueUpdate(update)`
  - 对 `css-update`：找到对应的 `<link>` 元素，创建新的 `<link>` 标签替换旧的，避免 FOUC（无样式闪烁）

#### HMRClient — 核心更新执行器（`shared/hmr.ts:170`）

`HMRClient` 是浏览器端 HMR 的核心类：

1. **queueUpdate**（`shared/hmr.ts:252`）：将多个更新排队，使用微任务合并同一批次的更新，保证执行顺序与发送顺序一致。

2. **fetchUpdate**（`shared/hmr.ts:264`）：执行单个模块更新的核心逻辑：
   - 从 `hotModulesMap` 中查找目标模块的注册信息（包含 `accept` 回调）
   - 如果是自接受或有匹配的回调，先调用 `dispose` 回调清理旧状态
   - **通过 `import()` 动态导入新模块**：
     ```ts
     // 非打包模式下的导入 URL 构造
     import(base + acceptedPathWithoutQuery.slice(1) + `?import&t=${timestamp}`)
     ```
     通过在 URL 中附加 `?import&t=timestamp` 时间戳，绕过浏览器缓存，强制获取最新版本的模块。
   - 如果模块处于循环导入中，对 `import()` 失败做 catch 处理，回退到页面刷新。
   - **调用 `import.meta.hot.accept` 回调**：导入完成后，执行注册的回调函数，将新模块传递给回调：
     ```ts
     for (const { deps, fn } of qualifiedCallbacks) {
       fn(deps.map((dep) => dep === acceptedPath ? fetchedModule : undefined))
     }
     ```

3. **HMRContext — `import.meta.hot` 的实现**（`shared/hmr.ts:24`）：
   - `accept(deps, callback)`：注册接受更新的回调，底层调用 `acceptDeps` 将回调存入 `hotModulesMap`
   - `dispose(callback)`：注册模块销毁时的清理回调
   - `invalidate(message)`：通知服务端该模块需要全页刷新
   - `on(event, callback)`：注册自定义事件监听
   - `send(event, data)`：向服务端发送自定义事件

### 1.6 .vue 文件热更新的完整流程图

```
开发者保存 .vue 文件
    │
    ▼
chokidar watcher 检测到文件变更
    │
    ▼
handleHMRUpdate('update', file, server)
    │
    ├─ 检查是否配置/环境文件 → 重启服务器
    ├─ 检查是否客户端文件 → full-reload
    │
    ▼
ModuleGraph.getModulesByFile(file) → 找到对应的 ModuleNode
    │
    ▼
执行插件 hotUpdate 钩子（允许过滤模块列表）
    │
    ▼
updateModules(environment, file, modules, timestamp)
    │
    ├─ 对每个模块调用 propagateUpdate()
    │   ├─ 自接受? → 边界 = 自身
    │   ├─ 父模块接受? → 边界 = 父模块
    │   └─ 无接受者? → 死路 → needFullReload = true
    │
    ├─ needFullReload? → hot.send({ type: 'full-reload' })
    │
    ▼
hot.send({ type: 'update', updates: [...] })
    │
    ▼ (WebSocket)
    │
浏览器 client.ts handleMessage
    │
    ▼
hmrClient.queueUpdate(update)
    │
    ▼
fetchUpdate:
    1. 查找 accept 回调
    2. 调用 dispose 清理
    3. import() 新模块（带时间戳）
    4. 执行 accept 回调（传入新模块）
```

---

## 2. 插件容器与 Rollup 兼容性

### 2.1 PluginContainer 架构

Vite 的插件系统设计为与 Rollup 插件兼容。核心实现在 `server/pluginContainer.ts` 中的 `EnvironmentPluginContainer` 类。

在新版 Vite 中，每个 environment 拥有独立的 `EnvironmentPluginContainer` 实例，通过 `createEnvironmentPluginContainer` 创建：

```ts
const container = new EnvironmentPluginContainer(environment, plugins, watcher, autoStart)
await container.resolveRollupOptions()
```

### 2.2 resolveId → load → transform 管线

这三个核心 hook 构成了请求处理管线，串联方式如下：

#### resolveId（`pluginContainer.ts:352`）

- **策略：`hookFirst`**（首个非空结果即返回）
- 遍历 `getSortedPlugins('resolveId')` 返回的插件列表
- 对每个插件：
  1. 检查 filter（`getCachedFilterForPlugin`），不匹配则跳过
  2. 调用插件的 `resolveId` handler
  3. 如果返回非空结果，**立即 break**，不再调用后续插件
  4. 结果可以是 `string`（id）或 `PartialResolvedId` 对象

```ts
for (const plugin of this.getSortedPlugins('resolveId')) {
  const result = await handler.call(ctx, rawId, importer, normalizedOptions)
  if (!result) continue
  // 第一个返回结果的插件胜出
  break
}
```

#### load（`pluginContainer.ts:478`）

- **策略：`hookFirst`**
- 遍历 `getSortedPlugins('load')` 返回的插件列表
- 第一个返回非空结果的插件胜出
- 如果所有插件都返回 `null`，则从文件系统读取源文件

```ts
for (const plugin of this.getSortedPlugins('load')) {
  const result = await handler.call(ctx, id, options)
  if (result != null) return result  // 首个非空结果
}
return null  // fallback to filesystem
```

#### transform（`pluginContainer.ts:529`）

- **策略：`hookSequential`**（所有插件依次执行，链式传递）
- 遍历 `getSortedPlugins('transform')` 返回的插件列表
- 每个插件的输出作为下一个插件的输入（code 逐步变换）
- SourceMap 通过 `sourcemapChain` 链式合并

```ts
for (const plugin of this.getSortedPlugins('transform')) {
  const result = await handler.call(ctx, code, id, optionsWithSSR)
  if (!result) continue
  if (isObject(result)) {
    code = result.code           // 传递给下一个插件
    if (result.map) ctx.sourcemapChain.push(result.map)
  } else {
    code = result
  }
}
return { code, map: ctx._getCombinedSourcemap() }
```

### 2.3 hookFirst vs hookSequential

| 策略 | 适用 hook | 行为 | 实现 |
|------|----------|------|------|
| **hookFirst** | `resolveId`, `load` | 遍历插件，首个非空结果即返回，后续插件不再调用 | `for` + `break` |
| **hookSequential** | `transform` | 所有插件依次执行，结果链式传递 | `for` + `code = result.code` |
| **hookParallel** | `buildStart`, `buildEnd`, `closeBundle` | 所有插件并行执行（除非标记 `sequential`） | `Promise.all` |

### 2.4 插件排序机制

通过 `createPluginHookUtils(plugins)` 创建排序工具：

- `getSortedPlugins(hookName)`：按 `enforce` 属性（`'pre'` → `'normal'` → `'post'`）排序
- `getSortedPluginHooks(hookName)`：同上，但返回 hook 函数

### 2.5 PluginContext — Rollup 兼容层

`PluginContext` 类实现了 Rollup 的 `RollupPluginContext` 接口（去除 `cache`），提供：

- `this.resolve(id, importer)` → 调用容器的 `resolveId`
- `this.load(options)` → 调用容器的 `load` + `transform`
- `this.parse(code)` → 使用 `rolldownParseAst` 解析 AST
- `this.addWatchFile(id)` → 注册文件监视
- `this.getModuleInfo(id)` → 从 ModuleGraph 获取模块信息
- `this.emitFile()` / `this.setAssetSource()` → **不兼容**，会发出警告

### 2.6 Vite 特有 hook 的调度

#### configureServer

在 `server/index.ts:945-953` 中调度，**在中间件注册之前**：

```ts
const postHooks: ((() => void) | void)[] = []
for (const hook of config.getSortedPluginHooks('configureServer')) {
  postHooks.push(await hook.call(configureServerContext, reflexServer))
}
// ... 注册内部中间件 ...
// ... 注册 postHooks（在 indexHtmlMiddleware 之前）...
postHooks.forEach((fn) => fn && fn())
```

`configureServer` 的设计允许插件：
- 在中间件链前部添加自定义中间件
- 返回一个函数作为 "post hook"，在内部中间件之后执行（如添加自定义路由）

#### transformIndexHtml

在 `plugins/html.ts:1338-1357` 中收集并排序：

```ts
for (const plugin of plugins) {
  const hook = plugin.transformIndexHtml
  if (typeof hook === 'function') {
    normalHooks.push(hook)
  } else {
    if (hook.order === 'pre') preHooks.push(handler)
    else if (hook.order === 'post') postHooks.push(handler)
    else normalHooks.push(handler)
  }
}
```

在 `server/middlewares/indexHtml.ts:532` 中，当请求 HTML 页面时调用 `server.transformIndexHtml(url, html)`，最终按 `pre → normal → post` 顺序执行所有 hook。

---

## 3. 依赖预构建

### 3.1 解决的问题

1. **CJS → ESM 转换**：许多 npm 包使用 CommonJS 或 UMD 格式，浏览器原生只支持 ESM。预构建将这些包转换为 ESM。
2. **性能优化**：某些包包含大量内部模块（如 lodash-es 有 600+ 个子模块），原生 ESM 导入会产生大量 HTTP 请求。预构建将它们打包为单文件，减少网络开销。
3. **统一模块格式**：处理混合模块格式（CJS 中的 `require` 与 ESM 混用），确保浏览器能正确加载。

### 3.2 入口扫描 — scan.ts

#### scanImports（`optimizer/scan.ts:112`）

扫描流程：

1. **计算入口文件**（`computeEntries`）：
   - 优先使用 `optimizeDeps.entries` 配置
   - 其次使用 `build.rollupOptions.input`
   - 默认使用 `**/*.html` glob 模式

2. **使用 Rolldown 的 `scan` API**（`optimizer/scan.ts:246-282`）：
   ```ts
   await scan({
     ...rolldownOptions,
     transform: transformOptions,
     input: entries,
     logLevel: 'silent',
     plugins,
   })
   ```
   `rolldownScanPlugin` 是扫描阶段的核心插件集，负责发现和外部化依赖。

3. **发现 bare import**（`optimizer/scan.ts:598-626`）：
   在 `vite:dep-scan:resolve` 插件中，通过正则 `/^[\w@][^:]/` 检测 bare import：
   ```ts
   if (/^[\w@][^:]/.test(id)) {
     const resolved = await resolve(id, importer)
     if (isInNodeModules(resolved) || include?.includes(id)) {
       if (isOptimizable(resolved, optimizeDepsOptions)) {
         depImports[id] = resolved  // 记录为需要预构建的依赖
       }
       return externalUnlessEntry({ path: id })  // 外部化，停止深入
     }
   }
   ```
   
   关键点：bare import 被记录到 `depImports` 后立即外部化，不会继续深入其内部依赖。

4. **HTML/Vue/Svelte 文件处理**：通过正则提取 `<script>` 标签中的 import 语句，对于 TS 内容追加 import 声明防止 esbuild 丢弃"未使用"的导入。

### 3.3 预构建打包 — optimizer.ts

#### runOptimizeDeps（`optimizer/index.ts:511`）

1. **准备阶段**：
   - 将依赖 ID 扁平化（`flattenId`），如 `@vue/reactivity` → `_vue_reactivity`
   - 创建临时处理目录 `node_modules/.vite/deps_temp_xxx`
   - 写入 `package.json`（`"type": "module"`）确保输出为 ESM

2. **使用 Rolldown 打包**（`optimizer/index.ts:831-867`）：
   ```ts
   const bundle = await rolldown({
     input: flatIdDeps,           // { '_vue_reactivity': '/path/to/reactivity.js' }
     plugins,                     // rolldownDepPlugin + 用户插件
     platform: 'browser',
     format: 'esm',
     resolve: { extensions: [...] },
   })
   await bundle.write({
     format: 'esm',
     sourcemap: true,
     dir: processingCacheDir,
     entryFileNames: '[name].js',
   })
   ```

3. **CJS 兼容处理**（`rolldownDepPlugin.ts`）：
   - `rolldownDepPlugin`：处理依赖的入口文件，将 CJS 导出转换为 ESM
   - `rolldownCjsExternalPlugin`：处理 `optimizeDeps.exclude` 中列出的 CJS 依赖的外部化

4. **结果提交**（commit）：
   - 原子性操作：先重命名旧目录为临时目录，再重命名新目录为正式目录
   - Windows 使用 `safeRename`（带重试机制）处理文件锁问题

### 3.4 缓存机制

#### 缓存位置

默认为 `node_modules/.vite/deps/`，可通过 `config.cacheDir` 自定义。SSR 环境后缀为 `_ssr`。

缓存目录内容：
```
node_modules/.vite/
  deps/
    _metadata.json         # 缓存元数据
    react.js               # 预构建产物
    react.js.map           # SourceMap
    lodash.js
    ...
```

#### 缓存元数据（`DepOptimizationMetadata`）

```ts
{
  hash: string,           // lockfileHash + configHash
  lockfileHash: string,   // 锁文件内容哈希
  configHash: string,     // 配置相关内容哈希
  browserHash: string,    // 浏览器请求版本哈希
  optimized: {},          // 已优化的依赖信息
  chunks: {},             // 公共块信息
  discovered: {},         # 运行时新发现的依赖
}
```

#### 缓存失效判断（`optimizer/index.ts:382-445`）

`loadCachedDepOptimizationMetadata` 在服务器启动时检查缓存有效性：

1. 读取 `_metadata.json` 文件
2. 比较 `lockfileHash`：计算当前锁文件（`package-lock.json`、`yarn.lock`、`pnpm-lock.yaml` 等）的哈希
3. 比较 `configHash`：计算当前配置（`optimizeDeps.include/exclude`、resolve 配置、插件列表等）的哈希
4. **如果哈希不匹配** → 删除旧缓存，触发重新构建
5. **如果 `force: true`** → 强制重新构建

#### 运行时新依赖发现

当浏览器请求一个未预构建的 bare import 时：

1. `registerMissingImport` 将其添加到 `metadata.discovered`
2. 使用防抖策略（100ms），等待更多缺失依赖被发现
3. 防抖结束后调用 `runOptimizer` 重新打包所有依赖
4. 比较新旧 `fileHash`，如果产物变化则触发全页刷新，否则保持浏览器状态

---

## 4. ModuleGraph 与模块导入关系

### 4.1 数据结构

#### EnvironmentModuleNode（`server/moduleGraph.ts:14`）

```ts
class EnvironmentModuleNode {
  url: string                           // 公共访问路径（以 / 开头）
  id: string | null                     // 解析后的文件系统路径 + query
  file: string | null                   // 文件系统路径（无 query）
  type: 'js' | 'css' | 'asset'
  
  importers: Set<ModuleNode>            // 谁导入了我（反向依赖）
  importedModules: Set<ModuleNode>      // 我导入了谁（正向依赖）
  
  acceptedHmrDeps: Set<ModuleNode>      // import.meta.hot.accept 声明的依赖
  acceptedHmrExports: Set<string> | null  // import.meta.hot.acceptExports 声明的导出
  importedBindings: Map<string, Set<string>> | null  // 从每个模块导入了哪些绑定
  isSelfAccepting?: boolean             // 是否自接受
  
  transformResult: TransformResult | null  // 缓存的转换结果
  lastHMRTimestamp: number              // 最后 HMR 更新时间戳
  invalidationState: TransformResult | 'HARD_INVALIDATED' | undefined  // 失效状态
  staticImportedUrls?: Set<string>      // 静态导入的 URL 集合
}
```

#### EnvironmentModuleGraph（`server/moduleGraph.ts:90`）

维护四个核心映射表：

```ts
class EnvironmentModuleGraph {
  urlToModuleMap: Map<string, ModuleNode>     // URL → ModuleNode
  idToModuleMap: Map<string, ModuleNode>      // ID → ModuleNode
  etagToModuleMap: Map<string, ModuleNode>    // ETag → ModuleNode（客户端环境）
  fileToModulesMap: Map<string, Set<ModuleNode>>  // 文件路径 → ModuleNode 集合（一对多，因为同一文件可有不同 query）
}
```

### 4.2 双向图的构建

#### 模块注册 — ensureEntryFromUrl（`moduleGraph.ts:333`）

当模块首次被请求时：

1. 调用 `_resolveUrl` 解析 URL 为 `[url, resolvedId, meta]`
2. 检查 `idToModuleMap` 是否已存在，如不存在则创建新 `ModuleNode`
3. 注册到 `urlToModuleMap`、`idToModuleMap`、`fileToModulesMap`

#### 导入关系更新 — updateModuleInfo（`moduleGraph.ts:252`）

`importAnalysis` 插件在 transform 阶段解析模块的 import 语句后，调用 `moduleGraph.updateModuleInfo` 更新双向图：

```ts
async updateModuleInfo(
  mod: ModuleNode,
  importedModules: Set<string | ModuleNode>,   // 我导入了谁
  importedBindings: Map<string, Set<string>> | null,
  acceptedModules: Set<string | ModuleNode>,   // accept 的依赖
  acceptedExports: Set<string> | null,
  isSelfAccepting: boolean,
  staticImportedUrls?: Set<string>,
)
```

**双向关系维护**：

1. **正向边**（我导入了谁）：
   ```ts
   for (const imported of importedModules) {
     if (typeof imported === 'string') {
       const dep = await this.ensureEntryFromUrl(imported)
       dep.importers.add(mod)  // 在被导入模块上记录反向引用
     } else {
       imported.importers.add(mod)
     }
   }
   mod.importedModules = new Set(resolveResults)
   ```

2. **清理旧关系**：
   ```ts
   prevImports.forEach((dep) => {
     if (!mod.importedModules.has(dep)) {
       dep.importers.delete(mod)  // 移除不再存在的反向引用
       if (!dep.importers.size) {
         noLongerImported.add(dep)  // 记录不再被任何模块导入的依赖
       }
     }
   })
   ```

3. **HMR 接受信息**：
   - `acceptedHmrDeps`：记录 `import.meta.hot.accept(['./dep'], cb)` 中声明的依赖
   - `acceptedHmrExports`：记录 `import.meta.hot.acceptExports(['foo', 'bar'])` 中声明的导出名
   - `importedBindings`：记录从每个依赖模块导入了哪些具体绑定（用于部分接受判定）

### 4.3 transformRequest 与 ModuleGraph 的交互

`transformRequest`（`server/transformRequest.ts:78`）在处理模块请求时与 ModuleGraph 的交互：

1. **查找模块**：先通过 `moduleGraph.getModuleByUrl(url)` 查找已注册模块
2. **缓存检查**：检查 `module.transformResult` 是否存在且有效
3. **软失效处理**（`handleModuleSoftInvalidation`）：如果模块被软失效（仅需要更新 import 时间戳），复用之前的 `transformResult`，用 MagicString 替换 import URL 中的时间戳，避免完整的 load → transform 流程
4. **完整处理**（`loadAndTransform`）：
   - 调用 `pluginContainer.resolveId(url)` 解析模块 ID
   - 调用 `moduleGraph._ensureEntryFromUrl(url, undefined, resolved)` 确保模块在图中注册
   - 调用 `pluginContainer.load(id)` 加载模块内容
   - 调用 `pluginContainer.transform(code, id)` 转换模块
   - `importAnalysis` 插件在 transform 阶段解析 import 语句，调用 `moduleGraph.updateModuleInfo` 注册双向关系
   - 调用 `moduleGraph.updateModuleTransformResult(mod, result)` 缓存转换结果

### 4.4 双向图在 HMR 边界判定中的作用

HMR 的核心问题：**当一个模块变更时，更新应该传播到哪里？**

双向图提供了回答这个问题所需的信息：

- **`importers`（反向边）**：从变更模块出发，沿 `importers` 向上传播，找到所有可能受影响的父模块。
- **`acceptedHmrDeps`**：在传播过程中检查父模块是否声明了接受该依赖的更新。如果 `importer.acceptedHmrDeps.has(mod)` 为 `true`，传播在此停止——这就是 **HMR 边界**。
- **`isSelfAccepting`**：如果变更模块自身声明了自接受，无需向上传播。
- **`importedBindings` + `acceptedHmrExports`**：支持部分接受优化——如果父模块只从子模块导入了 `foo`，而子模块声明 `acceptExports(['foo'])`，则无需传播。

```
变更模块 A
    │
    │ importers
    ▼
模块 B（acceptedHmrDeps.has(A) → 是 → B 是 HMR 边界）
    │
    │ importers  
    ▼
模块 C（无需知道 A 变更，因为 B 已经接受了）
```

如果 B 没有 `accept(A)`，传播继续到 C，以此类推。如果到顶都没有接受者，则触发全页刷新。

### 4.5 失效传播

当模块被标记为失效时（`invalidateModule`），失效也会沿 `importers` 传播：

```ts
mod.importers.forEach((importer) => {
  if (!importer.acceptedHmrDeps.has(mod)) {
    const shouldSoftInvalidateImporter =
      (importer.staticImportedUrls?.has(mod.url) || softInvalidate) &&
      importer.type === 'js'
    this.invalidateModule(importer, seen, timestamp, isHmr, shouldSoftInvalidateImporter)
  }
})
```

- 如果父模块静态导入了当前模块且类型为 JS，使用**软失效**（仅更新 import 时间戳）
- 否则使用**硬失效**（需要重新 load + transform）
- 如果父模块通过 `acceptedHmrDeps` 接受了当前模块，则不传播失效

这种优化大幅减少了 HMR 时的处理量——大部分模块只需要替换 import URL 中的时间戳，而不需要重新执行完整的转换管线。
