# Vite 源码深度分析

## 1. HMR 热更新完整流程

当开发者修改一个 `.vue` 文件并保存时，Vite 的 HMR 热更新会经历以下完整链路：

### 1.1 文件系统 Watcher 触发

Vite 使用 `chokidar` 监听文件系统变化（在 `src/node/watch.ts` 中初始化）。当文件被修改时，`handleHMRUpdate` 函数被调用。

### 1.2 `server/hmr.ts` 中的处理

**入口函数：`handleHMRUpdate()`** (hmr.ts:380-638)

1. **特殊文件判断**：首先判断是否是配置文件、环境变量文件或 Vite 客户端文件：
   - 如果是 `vite.config.*` 或其依赖 → 重启服务器
   - 如果是 `.env` 文件 → 重启服务器
   - 如果是 `@vite/client` 自身 → 全页面刷新

2. **查找受影响模块**：通过 `moduleGraph.getModulesByFile(file)` 获取与该文件关联的所有模块。

3. **插件 hook 处理**：调用 `hotUpdate` / `handleHotUpdate` hook，允许插件过滤模块。

4. **`updateModules()` 函数** (hmr.ts:642-754)：
   - 遍历受影响模块，调用 `propagateUpdate()` 向上查找 HMR 边界
   - 收集所有需要更新的边界模块
   - 决定是"页面级刷新"还是"模块级热替换"

### 1.3 ModuleGraph 中边界判定

**`propagateUpdate()` 函数** (hmr.ts:768-855)

该函数负责从被修改的模块向上遍历导入链，找到 HMR 接受边界：

```typescript
function propagateUpdate(
  node: EnvironmentModuleNode,
  traversedModules: Set<EnvironmentModuleNode>,
  boundaries: PropagationBoundary[],
  currentChain: EnvironmentModuleNode[] = [node],
): HasDeadEnd
```

**边界查找逻辑**：

1. **自接受模块** (`isSelfAccepting`)：如果模块调用了 `import.meta.hot.accept()` 且没有依赖列表，它就是一个边界。
   
2. **依赖接受** (`acceptedHmrDeps`)：如果某个导入者的 `acceptedHmrDeps` 集合包含当前模块，该导入者是边界。

3. **导出接受** (`acceptedHmrExports`)：检查导入者是否只使用了被接受的导出子集。

4. **向上遍历**：如果都不满足，继续遍历 `node.importers` 递归查找。

5. **死胡同判断**：如果遍历到根模块（没有 importers）且没有找到边界 → 返回 `true` 表示需要全页面刷新。

### 1.4 页面级刷新 vs 模块级热替换

在 `updateModules()` 中：

- **模块级热替换**：找到边界后，构建 `updates` 数组，包含：
  - `type`: `'js-update'` 或 `'css-update'`
  - `path`: 边界模块的 URL
  - `acceptedPath`: 接受更新的模块路径
  - `timestamp`: 更新时间戳
  - `explicitImportRequired`: 是否需要显式导入
  - `isWithinCircularImport`: 是否在循环导入中

- **页面级刷新** (`full-reload`)：触发条件包括：
  - `propagateUpdate()` 返回死胡同 (`hasDeadEnd = true`)
  - 修改的是 HTML 入口文件
  - 模块在循环导入中
  - 首次更新时已有错误覆盖层

### 1.5 WebSocket 消息发送 (`server/ws.ts`)

服务端通过 `environment.hot.send()` 发送消息，最终由 `createWebSocketServer()` 中的 `send()` 方法处理 (ws.ts:378-394)：

```typescript
// 消息格式 - HotPayload 类型
type HotPayload = 
  | { type: 'connected' }
  | { type: 'ping' }
  | { type: 'update'; updates: Update[] }
  | { type: 'full-reload'; path?: string; triggeredBy?: string }
  | { type: 'prune'; paths: string[] }
  | { type: 'error'; err: ErrorPayload }
  | { type: 'custom'; event: string; data?: any }
```

消息通过 `JSON.stringify()` 序列化后，使用 `ws.send()` 发送到所有已连接客户端。

### 1.6 浏览器端处理 (`client/client.ts`)

**消息接收**：`handleMessage()` 函数 (client.ts:206-338) 根据 `payload.type` 分发处理：

1. **`'update'` 类型** (client.ts:211-277)：
   - 遍历 `payload.updates`
   - 对于 `'js-update'`：调用 `hmrClient.queueUpdate(update)`
   - 对于 `'css-update'`：直接替换 `<link>` 标签的 href

2. **`'full-reload'` 类型** (client.ts:292-312)：
   - 调用 `location.reload()` 刷新页面
   - 如果是特定 HTML 文件，只在对应路径刷新

3. **模块更新执行**：通过 `importUpdatedModule()` 函数动态导入新版本：

```typescript
async function importUpdatedModule({
  acceptedPath,
  timestamp,
  explicitImportRequired,
  isWithinCircularImport,
}) {
  const importPromise = import(
    base + acceptedPathWithoutQuery.slice(1) +
    `?${explicitImportRequired ? 'import&' : ''}t=${timestamp}`
  )
  return await importPromise
}
```

4. **HMR 回调执行**：导入新模块后，调用 `import.meta.hot.accept()` 注册的回调函数，由 `HMRClient` 和 `HMRContext` 类管理（在 `src/shared/hmr.ts` 中实现）。

---

## 2. 插件容器：Rollup 插件兼容实现

Vite 的插件容器在 `server/pluginContainer.ts` 中实现，核心是 `EnvironmentPluginContainer` 类。

### 2.1 `PluginContainer` 类的请求处理管线

插件容器将 Rollup 的三个核心 hook 串联成请求处理流水线：

**1. `resolveId` 阶段** (pluginContainer.ts:352-476)：

```typescript
async resolveId(
  rawId: string,
  importer: string | undefined,
  options?: {...}
): Promise<PartialResolvedId | null>
```

- 遍历所有注册了 `resolveId` hook 的插件（按 `order: 'pre' | undefined | 'post'` 排序）
- 第一个返回非 `null` 结果的插件终止遍历（`hookFirst` 策略）
- 支持通过 `skip` / `skipCalls` 跳过某些插件
- 规范化路径：外部 URL、虚拟模块（含 `\0`）保持不变，本地路径用 `normalizePath` 处理

**2. `load` 阶段** (pluginContainer.ts:478-527)：

```typescript
async load(id: string): Promise<LoadResult | null>
```

- 按顺序调用插件的 `load` hook
- 第一个返回非 `null` 结果的插件终止遍历（`hookFirst` 策略）
- 如果所有插件都返回 `null`，容器会尝试直接从文件系统读取（在 `transformRequest.ts` 中处理）

**3. `transform` 阶段** (pluginContainer.ts:529-620)：

```typescript
async transform(
  code: string,
  id: string,
  options?: {...}
): Promise<{ code: string; map: SourceMap | null; moduleType?: ModuleType }>
```

- 所有插件的 `transform` hook **依次执行**（`hookSequential` 策略）
- 每个插件接收前一个插件的输出 `code` 作为输入
- 累积 source map，最终通过 `combineSourcemaps()` 合并
- 支持 `moduleType` 传递，允许插件改变模块类型

### 2.2 `hookFirst` vs `hookSequential`

**`hookFirst`（第一个赢）**：
- 应用于：`resolveId`、`load`
- 机制：遍历插件直到第一个返回非 null 值
- 原因：一个模块只能有一个解析结果和一个加载结果

**`hookSequential`（顺序执行）**：
- 应用于：`transform`、`buildStart`、`buildEnd`、`watchChange`、`closeBundle`
- 机制：所有插件依次执行，前一个的输出作为后一个的输入
- 原因：多个插件可能需要对同一代码进行转换

**`hookParallel`（并行执行）**：
- 应用于：`buildStart`、`buildEnd`、`watchChange`、`closeBundle`（在 `hookParallel` 方法中）
- 机制：使用 `Promise.all()` 并行执行
- 可通过 `{ sequential: true }` 强制顺序执行

### 2.3 Vite 特有 hook 的调度

Vite 在 Rollup 插件 API 基础上扩展了一些特有 hook，它们的调度位置如下：

**1. `configureServer`**：
- 调度位置：`server/index.ts` 中创建服务器时
- 用于配置开发服务器中间件

**2. `transformIndexHtml`**：
- 调度位置：`server/middlewares/indexHtml.ts`
- 用于转换 HTML 入口文件

**3. `hotUpdate` / `handleHotUpdate`**：
- 调度位置：`server/hmr.ts` 的 `handleHMRUpdate()` 中 (hmr.ts:481-560)
- 用于自定义 HMR 更新逻辑

**4. `config` / `configResolved`**：
- 调度位置：`node/config.ts` 配置解析时
- 用于修改和读取配置

### 2.4 插件上下文 (`PluginContext`)

插件容器提供了完整的 Rollup 插件上下文：

- `ResolveIdContext` (pluginContainer.ts:1033-1045)：为 `resolveId` hook 提供
- `LoadPluginContext` (pluginContainer.ts:1047-1061)：为 `load` hook 提供
- `TransformPluginContext` (pluginContainer.ts:1063-1173)：为 `transform` hook 提供

上下文包含：
- `this.resolve()`：递归解析模块
- `this.load()`：加载模块
- `this.addWatchFile()`：添加监听文件
- `this.getModuleInfo()`：获取模块信息
- `this.error()` / `this.warn()`：错误和警告处理

---

## 3. 依赖预构建 (`optimizer/`)

### 3.1 解决的问题

Vite 的依赖预构建解决了两个核心问题：

1. **CommonJS 兼容性**：浏览器只支持 ESM，许多 npm 包仍然是 CJS 格式
2. **性能优化**：将一个包的多个内部文件打包成单个 ESM 模块，减少 HTTP 请求数

### 3.2 入口扫描 (`optimizer/scan.ts`)

**`scanImports()` 函数** (scan.ts:112-192) 是扫描的入口：

1. **计算入口点** (`computeEntries()`):
   - 优先使用 `optimizeDeps.entries` 配置
   - 其次使用 `build.rollupOptions.input`
   - 默认扫描所有 `**/*.html` 文件

2. **Rolldown 扫描**：使用 `rolldown/experimental` 的 `scan()` API 进行快速扫描

3. **扫描插件链** (`rolldownScanPlugin()`):
   - `vite:dep-scan:resolve-external-url`: 外部 URL 直接 external
   - `vite:dep-scan:resolve-data-url`: data URL 直接 external
   - `vite:dep-scan:local-scripts`: 处理 Vue/Svelte 中的 `<script>`
   - `vite:dep-scan:resolve`: **核心插件**，识别 bare import

**Bare Import 识别逻辑** (scan.ts:597-626)：

```typescript
// bare imports: record and externalize
if (/^[\w@][^:]/.test(id)) {
  // 排除列表检查
  if (moduleListContains(exclude, id)) {
    return externalUnlessEntry({ path: id })
  }
  
  const resolved = await resolve(id, importer)
  if (resolved) {
    if (isInNodeModules(resolved) || include?.includes(id)) {
      // 记录为需要预构建的依赖
      if (isOptimizable(resolved, optimizeDepsOptions)) {
        depImports[id] = resolved  // 记录 bare import
      }
      return externalUnlessEntry({ path: id })
    }
  }
}
```

### 3.3 预构建过程 (`optimizer/index.ts`)

**`runOptimizeDeps()` 函数** (index.ts:511-759)：

1. **准备阶段**：
   - 创建临时处理目录 `node_modules/.vite/deps_temp_<hash>`
   - 写入 `package.json` 设置 `type: "module"`

2. **Rolldown 打包** (`prepareRolldownOptimizerRun()`):
   - 使用 `rolldown`（Vite 的 Rust 打包器）进行打包
   - 配置 `format: 'esm'` 输出 ESM 格式
   - 关键插件：
     - `rolldownCjsExternalPlugin`: 处理排除的依赖
     - `rolldownDepPlugin`: 依赖处理插件（`optimizer/rolldownDepPlugin.ts`）

3. **输出处理**：
   - 每个依赖打包为 `[flattenId].js`
   - 生成 source map
   - 计算 `fileHash` 用于缓存校验

4. **提交阶段**：
   - 写入 `_metadata.json` 元数据文件
   - 原子重命名：临时目录 → 最终目录
   - 确保缓存一致性

### 3.4 缓存位置与结构

**缓存目录**：
- 默认：`node_modules/.vite/deps/`
- 可通过 `config.cacheDir` 配置
- SSR 环境：`node_modules/.vite/deps_ssr/`

**缓存内容**：
```
node_modules/.vite/deps/
├── package.json          # {"type": "module"}
├── _metadata.json        # 元数据（重要）
├── react.js              # 预构建的依赖
├── react.js.map          # source map
├── react-dom.js
├── react-dom.js.map
└── ...
```

**`_metadata.json` 结构** (index.ts:1056-1099)：
```json
{
  "hash": "...",              // 主哈希（lockfile + config）
  "lockfileHash": "...",      // 仅 lockfile 哈希
  "configHash": "...",        // 仅 config 哈希
  "browserHash": "...",       // 浏览器缓存用哈希
  "optimized": {
    "react": {
      "src": "/path/to/node_modules/react/index.js",
      "file": "/path/to/node_modules/.vite/deps/react.js",
      "fileHash": "...",
      "needsInterop": false
    }
  },
  "chunks": { ... }
}
```

### 3.5 缓存失效判断

**`loadCachedDepOptimizationMetadata()` 函数** (index.ts:382-445)：

缓存失效条件：

1. **Lockfile 变化**：
   ```typescript
   if (cachedMetadata.lockfileHash !== getLockfileHash(environment)) {
     // 重新优化
   }
   ```
   - 支持多种 lockfile：`package-lock.json`、`.yarn-state.yml`、`.pnp.cjs`、`.pnpm/lock.yaml`、`bun.lockb` 等

2. **配置变化**：
   ```typescript
   if (cachedMetadata.configHash !== getConfigHash(environment)) {
     // 重新优化
   }
   ```
   - 影响因素：`define`、`resolve`、`optimizeDeps` 配置、插件列表等

3. **手动强制**：
   - 命令行：`vite --force`
   - 配置：`optimizeDeps.force: true`

4. **运行时新发现**：
   - 当运行时发现新的 bare import 时，调用 `registerMissingImport()`
   - 触发重新预构建，然后发送 `full-reload` 消息

5. **依赖内容变化**：
   - 通过 `fileHash` 检测单个依赖文件是否变化
   - 可以只重构建变化的依赖

---

## 4. ModuleGraph 模块图

### 4.1 数据结构 (`server/moduleGraph.ts`)

**`EnvironmentModuleNode` 类** (moduleGraph.ts:14-82) 代表单个模块节点：

```typescript
class EnvironmentModuleNode {
  url: string                    // 对外服务的 URL 路径
  id: string | null             // 解析后的文件系统路径 + query
  file: string | null           // 清理后的文件路径
  type: 'js' | 'css' | 'asset'  // 模块类型
  
  // 双向图核心
  importers: Set<EnvironmentModuleNode>        // 谁导入了我
  importedModules: Set<EnvironmentModuleNode>  // 我导入了谁
  
  // HMR 相关
  acceptedHmrDeps: Set<EnvironmentModuleNode>  // 接受的依赖
  acceptedHmrExports: Set<string> | null       // 接受的导出
  isSelfAccepting?: boolean                    // 是否自接受
  importedBindings: Map<string, Set<string>>   // 从各模块导入的绑定
  
  // 缓存状态
  transformResult: TransformResult | null
  lastHMRTimestamp: number
  invalidationState: TransformResult | 'HARD_INVALIDATED' | undefined
}
```

**`EnvironmentModuleGraph` 类** (moduleGraph.ts:90-489) 管理整个模块图：

```typescript
class EnvironmentModuleGraph {
  urlToModuleMap: Map<string, EnvironmentModuleNode>           // URL → 模块
  idToModuleMap: Map<string, EnvironmentModuleNode>            // ID → 模块
  fileToModulesMap: Map<string, Set<EnvironmentModuleNode>>    // 文件 → 模块集合
  etagToModuleMap: Map<string, EnvironmentModuleNode>          // ETag → 模块
}
```

### 4.2 双向图的构建

双向图在 `transformRequest.ts` 的处理过程中逐步构建：

**1. 模块创建**：
- 当模块首次被请求时，`doTransform()` 调用 `moduleGraph._ensureEntryFromUrl()`
- 创建新的 `EnvironmentModuleNode` 并注册到各个 Map 中

**2. 导入关系记录**：
- 在 `importAnalysis` 插件中分析代码的 import 语句
- 收集所有导入的模块 URL
- 调用 `moduleGraph.updateModuleInfo()` 更新关系

**`updateModuleInfo()` 函数** (moduleGraph.ts:252-331)：

```typescript
async updateModuleInfo(
  mod: EnvironmentModuleNode,
  importedModules: Set<string | EnvironmentModuleNode>,
  importedBindings: Map<string, Set<string>> | null,
  acceptedModules: Set<string | EnvironmentModuleNode>,
  acceptedExports: Set<string> | null,
  isSelfAccepting: boolean,
): Promise<Set<EnvironmentModuleNode> | undefined>
```

**双向关系建立**：
```typescript
// 对于每个导入的模块
for (const imported of importedModules) {
  if (typeof imported === 'string') {
    // 确保依赖模块存在
    this.ensureEntryFromUrl(imported).then((dep) => {
      // 建立反向关系：dep.importers 添加当前模块
      dep.importers.add(mod)
    })
  } else {
    imported.importers.add(mod)
  }
}

// 建立正向关系
mod.importedModules = nextImports  // 当前模块的导入集合
```

**旧关系清理**：
```typescript
// 移除不再导入的依赖的反向引用
prevImports.forEach((dep) => {
  if (!mod.importedModules.has(dep)) {
    dep.importers.delete(mod)
    if (!dep.importers.size) {
      // 依赖不再被任何模块导入
      noLongerImported.add(dep)
    }
  }
})
```

### 4.3 HMR 边界判定中的作用

ModuleGraph 的双向图结构是 HMR 边界查找的核心：

**1. 从修改模块向上查找** (`propagateUpdate()`):
- 使用 `node.importers` 向上遍历导入链
- 检查每个节点是否是 HMR 边界（自接受或接受依赖）

**2. 循环导入检测** (`isNodeWithinCircularImports()`):
- 使用 `node.importers` 和导入链 `nodeChain`
- 检测边界模块是否在循环导入中
- 如果是，标记为需要页面刷新

**3. 模块失效传播** (`invalidateModule()`):
- 使用 `node.importers` 向上传播失效
- 对没有接受该模块的导入者进行软失效或硬失效
- 软失效：只更新导入时间戳，不重新转换
- 硬失效：清空 `transformResult`，下次请求重新转换

**4. 导出级接受判断**：
- 使用 `importedBindings` 检查导入者实际使用了哪些导出
- 与 `acceptedHmrExports` 对比，如果全部在接受列表中，则可以跳过该导入者

### 4.4 模块查询 API

ModuleGraph 提供多种查询方式：

| 方法 | 用途 |
|------|------|
| `getModuleByUrl(url)` | 通过服务 URL 查找 |
| `getModuleById(id)` | 通过解析后的 ID 查找 |
| `getModulesByFile(file)` | 通过文件路径查找（可能返回多个） |
| `getModuleByEtag(etag)` | 通过 ETag 查找 |

这种多索引设计支持：
- 同一文件可能对应多个模块（不同 query）
- 同一模块可能通过多个 URL 访问
- 快速缓存命中检查
