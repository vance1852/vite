# Vite 源码深度分析

本文档基于 Vite 源码（`packages/vite/src/` 目录）进行深度分析。

---

## 1. HMR 热更新机制

当开发者修改一个 `.vue` 文件并保存时，Vite 的 HMR 热更新完整链路如下：

### 1.1 文件系统 Watcher 触发

文件变化首先被 `chokidar` 文件监听器捕获，触发 `handleHMRUpdate` 函数（`server/hmr.ts:380-638`）。

### 1.2 模块边界判定流程

**核心函数：`propagateUpdate`（`server/hmr.ts:768-855`）

HMR 边界判定的核心逻辑：

```typescript
function propagateUpdate(
  node: EnvironmentModuleNode,
  traversedModules: Set<EnvironmentModuleNode>,
  boundaries: PropagationBoundary[],
  currentChain: EnvironmentModuleNode[] = [node],
): HasDeadEnd {
  // 1. 自接受模块（self-accepting）
  if (node.isSelfAccepting) {
    boundaries.push({
      boundary: node,
      acceptedVia: node,
      isWithinCircularImport: isNodeWithinCircularImports(node, currentChain),
    })
    return false
  }

  // 2. 部分接受的模块（部分导出被接受）
  if (node.acceptedHmrExports) {
    boundaries.push({
      boundary: node,
      acceptedVia: node,
      isWithinCircularImport: isNodeWithinCircularImports(node, currentChain),
    })
  } else if (!node.importers.size) {
    return true // 死端，需要 full-reload
  }

  // 3. 递归向上查找接受此模块的 importers
  for (const importer of node.importers) {
    if (importer.acceptedHmrDeps.has(node)) {
      // importer 显式接受了此依赖
      boundaries.push({
        boundary: importer,
        acceptedVia: node,
        isWithinCircularImport: isNodeWithinCircularImports(importer, subChain),
      })
      continue
    }
    // 递归传播
    if (propagateUpdate(importer, traversedModules, boundaries, subChain)) {
      return true
    }
  }
  return false
}
```

**边界判定规则**：

- **模块自接受**：`module.isSelfAccepting = true` → 模块级热替换
- **依赖被接受**：importer.acceptedHmrDeps.has(node) → 向上找到接受边界
- **导出部分接受**：acceptedHmrExports 集合匹配 importedBindings → 部分接受
- **无 importers 且不接受** → 死端 → 页面级刷新

### 1.3 页面级刷新 vs 模块级热替换

在 `updateModules` 函数（`server/hmr.ts:642-754`）中决定：

```typescript
// 需要 full-reload 的情况：
1. needFullReload = true 当：
   - modules 为空（根模块失效）
   - propagateUpdate 返回 true（找不到接受边界）
   - 存在循环导入且无法恢复执行顺序
   - HTML 文件变更（非 JS 模块形式导入的 HTML）

// 模块级热替换：
updates.push({
  type: 'js-update' | 'css-update',
  timestamp,
  path: normalizeHmrUrl(boundary.url),
  acceptedPath: normalizeHmrUrl(acceptedVia.url),
  explicitImportRequired,
  isWithinCircularImport,
})
```

### 1.4 WebSocket 消息格式

服务端通过 `server/ws.ts` 发送消息，消息类型定义在 `#types/hmrPayload`：

```typescript
// 更新消息格式
{
  type: 'update',
  updates: [
    {
      type: 'js-update',
      timestamp: number,
      path: string,           // 边界模块 URL
      acceptedPath: string,   // 被接受的模块路径
      explicitImportRequired: boolean,
      isWithinCircularImport: boolean,
    }
  ]
}

// 全量刷新消息
{
  type: 'full-reload',
  path?: string,
  triggeredBy?: string
}

// 错误消息
{
  type: 'error',
  err: {
    message: string,
    stack: string,
    frame?: string,
    loc?: { file: string, line: number, column: number }
  }
}
```

### 1.5 浏览器端模块更新流程

`client/client.ts:206-338 处理消息：

```typescript
async function handleMessage(payload: HotPayload) {
  switch (payload.type) {
    case 'update':
      // JS 更新：排队更新
      payload.updates.map(update => {
        if (update.type === 'js-update') {
          return hmrClient.queueUpdate(update)
        }
        // CSS 更新：直接替换 link 标签
      })
      break
    case 'full-reload':
      pageReload() // 防抖 20ms
      break
  }
}

// 导入新模块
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
  // 执行 accept 回调由 shared/hmr.ts 中的 HMRContext 处理
}
```

**`import.meta.hot.accept` 回调执行：

- 客户端 `shared/hmr.ts 中的 `HMRContext` 类管理
- 新模块导入后，调用注册的 accept 回调
- 支持接受特定依赖或自接受

---

## 2. 插件容器（Plugin Container）

### 2.1 Rollup 插件兼容实现

`EnvironmentPluginContainer` 类（`server/pluginContainer.ts:175-658`）实现了 Rollup 插件兼容层。

### 2.2 核心 Hook 串联管线

**请求处理管线**：`resolveId` → `load` → `transform`

```typescript
// 1. resolveId 阶段（hookFirst：第一个非 null 返回值胜出
async resolveId(rawId, importer, options) {
  for (const plugin of this.getSortedPlugins('resolveId')) {
    const result = await plugin.resolveId?.call(ctx, rawId, importer, options)
    if (result) {
      // resolveId() is hookFirst - first non-null result is returned.
      break
    }
  }
}

// 2. load 阶段（hookFirst：第一个非 null 返回值胜出
async load(id) {
  for (const plugin of this.getSortedPlugins('load')) {
    const result = await plugin.load?.call(ctx, id)
    if (result != null) {
      return result
    }
  }
}

// 3. transform 阶段（hookSequential：所有插件顺序执行，代码链式传递
async transform(code, id, options) {
  for (const plugin of this.getSortedPlugins('transform')) {
    const result = await plugin.transform?.call(ctx, code, id, options)
    if (result) {
      code = result.code || result
    }
  }
  return { code, map: ctx._getCombinedSourcemap() }
}
```

### 2.3 Hook 调用策略

**hookFirst**（resolveId, load）：

```typescript
// 第一个非 null 返回值即终止链，后续插件不再执行
// 适用于：路径解析、文件加载

**hookSequential**（transform）：

```typescript
// 所有插件按顺序执行
// 每个插件的输出作为下一个插件的输入
// 适用于：代码转换、SourceMap 合并

**hookParallel**（buildStart, buildEnd, closeBundle, watchChange）：

```typescript
private async hookParallel<H extends AsyncPluginHooks & ParallelPluginHooks>(
  hookName: H,
  context: (plugin: Plugin) => ThisType<FunctionPluginHooks[H]>,
  args: (plugin: Plugin) => Parameters<FunctionPluginHooks[H]>,
) {
  const parallelPromises: Promise<unknown>[] = []
  for (const plugin of this.getSortedPlugins(hookName)) {
    const handler = getHookHandler(plugin[hookName])
    if (plugin[hookName]?.sequential) {
      await Promise.all(parallelPromises)
      parallelPromises.length = 0
      await handler.apply(context(plugin), args(plugin))
    } else {
      parallelPromises.push(handler.apply(context(plugin), args(plugin)))
    }
  }
  await Promise.all(parallelPromises)
}
```

### 2.4 Vite 特有 Hook 调度

**configureServer**：

- 位置：`server/index.ts` 中服务器初始化时调用
- 用于：添加自定义中间件、访问服务器实例

```typescript
// 调用时机：创建服务器后，listen 之前
for (const plugin of plugins) {
  if (plugin.configureServer) {
    plugin.configureServer(server)
  }
}
```

**transformIndexHtml**：

- 位置：`server/middlewares/indexHtml.ts
- 用于：转换 HTML 入口文件
- 支持：字符串替换、注入脚本

```typescript
// 调用时机：HTML 请求处理时
html = await plugin.transformIndexHtml?.call(ctx, url, html, originalUrl)
```

**hotUpdate**：

- 位置：`server/hmr.ts:341-378`
- 用于：自定义 HMR 更新逻辑
- 可以过滤需要更新的模块

---

## 3. 依赖预构建（Dependency Pre-Bundling）

### 3.1 解决的核心问题

1. **CommonJS 兼容**：将 CJS 模块转换为 ESM
2. **性能优化**：将多个内部模块打包成单文件，减少 HTTP 请求
3. **缓存加速**：预构建产物缓存到 `node_modules/.vite/deps`

### 3.2 入口扫描（scan.ts）

**扫描流程**：`scanImports` 函数（`optimizer/scan.ts:112-192`）

```typescript
export function scanImports(environment: ScanEnvironment) {
  // 1. 计算入口文件
  const entries = await computeEntries(environment)
  // - explicitEntryPatterns → glob 匹配
  // - build.rollupOptions.input → Rollup 入口
  // - 默认：**/*.html

  // 2. 使用 rolldown 扫描依赖
  const context = await prepareRolldownScanner(
    environment,
    entries,
    deps,
    missing,
  )
  await context.build()
}
```

**bare import 发现**：`rolldownScanPlugin`（`optimizer/scan.ts:341-730`）

```typescript
// 核心逻辑：
1. 匹配 `/^[\w@][^:]/.test(id) → bare import
2. 排除：
   - moduleListContains(exclude, id) → 排除列表
3. 解析：await resolve(id, importer)
4. 判断：isInNodeModules(resolved) → 是依赖
   → depImports[id] = resolved 记录依赖
   → externalize 停止递归扫描
5. isScannable(resolved) → 是链接包（workspace）
   → 继续递归扫描
```

### 3.3 依赖打包转换

**打包执行**：`runOptimizeDeps` 函数（`optimizer/index.ts:511-759`）

```typescript
// 使用 rolldown 打包：
await rolldown({
  input: flatIdDeps,  // 扁平化依赖 ID 映射
  plugins: [
    rolldownCjsExternalPlugin(),  // CJS 外部化处理
    rolldownDepPlugin(),       // 依赖处理插件
  ],
  platform: 'browser' | 'node',
  format: 'esm',  // 输出 ESM 格式
})
```

**CJS 转 ESM**：

- `rolldownDepPlugin` 处理 CommonJS 模块
- 自动检测 `needsInterop`：
  - `hasModuleSyntax = false → CJS/UMD
  - 导出不匹配（生成 default 与原导出不匹配

### 3.4 缓存机制

**缓存位置**：

```typescript
// 缓存目录
getDepsCacheDir(environment) → node_modules/.vite/deps
// 分环境：client → deps，ssr → deps_ssr
```

**缓存文件结构**：

```
node_modules/.vite/deps/
  ├── _metadata.json    # 元数据（hash、优化信息）
  ├── react.js         # 预构建的依赖
  ├── react.js.map     # SourceMap
  └── package.json      # {"type": "module"}
```

### 3.5 缓存失效判断

**`loadCachedDepOptimizationMetadata`**（`optimizer/index.ts:382-445`）：

```typescript
// 缓存有效条件：
1. lockfileHash 匹配 → 依赖版本未变
2. configHash 匹配 → 配置未变

// 缓存失效触发：
- lockfile 变化（package-lock.json, pnpm-lock.yaml 等）
- vite 配置变化（optimizeDeps、plugins、resolve 等）
- optimizeDeps.force = true 强制重新构建
```

**Hash 计算**：

```typescript
function getDepHash(environment) {
  lockfileHash = hash(lockfile content + patches dir mtime)
  configHash = hash({ define, root, resolve, plugins, optimizeDeps })
  hash = hash(lockfileHash + configHash)
}
```

---

## 4. ModuleGraph 模块图

### 4.1 ModuleNode 结构

`EnvironmentModuleNode` 类（`server/moduleGraph.ts:14-82`）：

```typescript
class EnvironmentModuleNode {
  // 基本信息
  url: string                    // 服务端 URL 路径
  id: string | null           // 解析后的文件系统路径 + query
  file: string | null         // 清理后的文件路径
  type: 'js' | 'css' | 'asset'

  // 双向引用关系
  importers: Set<EnvironmentModuleNode>        // 谁导入了我
  importedModules: Set<EnvironmentModuleNode>    // 我导入了谁

  // HMR 相关
  acceptedHmrDeps: Set<EnvironmentModuleNode>     // 接受的热更新依赖
  acceptedHmrExports: Set<string> | null      // 接受的导出名称
  importedBindings: Map<string, Set<string>> | null  // 导入的绑定
  isSelfAccepting?: boolean                     // 是否自接受

  // 转换结果缓存
  transformResult: TransformResult | null
}
```

### 4.2 ModuleGraph 维护

`EnvironmentModuleGraph` 类（`server/moduleGraph.ts:90-488`）：

```typescript
class EnvironmentModuleGraph {
  urlToModuleMap: Map<string, EnvironmentModuleNode>
  idToModuleMap: Map<string, EnvironmentModuleNode>
  fileToModulesMap: Map<string, Set<EnvironmentModuleNode>>

  // 核心方法：确保模块存在
  async ensureEntryFromUrl(rawUrl, setIsSelfAccepting = true) {
    // 1. 解析 URL → id
    const [url, resolvedId, meta] = await this._resolveUrl(rawUrl)
    // 2. 检查是否已存在
    mod = this.idToModuleMap.get(resolvedId)
    if (!mod) {
      // 3. 创建新模块节点
      mod = new EnvironmentModuleNode(url, this.environment, setIsSelfAccepting)
      // 4. 注册到各 Map
      this.urlToModuleMap.set(url, mod)
      this.idToModuleMap.set(resolvedId, mod)
      this.fileToModulesMap.get(file)?.add(mod)
    }
    return mod
  }
}
```

### 4.3 transformRequest 与 ModuleGraph 交互

**`transformRequest`** 函数（`server/transformRequest.ts:78-148`）：

```typescript
export function transformRequest(environment, url, options) {
  // 1. 检查缓存
  const module = await environment.moduleGraph.getModuleByUrl(url)
  if (module?.transformResult) {
    return module.transformResult
  }

  // 2. 加载和转换
  const result = await loadAndTransform(environment, id, url, options)

  // 3. 更新 ModuleGraph（在 importAnalysis 插件中）
  return result
}
```

**导入关系记录**：在 `plugins/importAnalysis.ts` 插件中：

```typescript
// transform 阶段分析导入后，调用：
await moduleGraph.updateModuleInfo(
  mod,                     // 当前模块
  importedModules,           // 导入的模块集合
  importedBindings,        // 导入绑定 Map
  acceptedModules,         // 接受的 HMR 依赖
  acceptedExports,         // 接受的导出
  isSelfAccepting,       // 是否自接受
  staticImportedUrls,    // 静态导入 URL 集合
)
```

**`updateModuleInfo`** 方法（`server/moduleGraph.ts:252-331`）：

```typescript
async updateModuleInfo(
  mod: EnvironmentModuleNode,
  importedModules: Set<string | EnvironmentModuleNode>,
  importedBindings: Map<string, Set<string>> | null,
  acceptedModules: Set<string | EnvironmentModuleNode>,
  acceptedExports: Set<string> | null,
  isSelfAccepting: boolean,
) {
  // 1. 更新 importedModules
  for (const imported of importedModules) {
    const dep = typeof imported === 'string'
      ? await this.ensureEntryFromUrl(imported)
      : imported
    dep.importers.add(mod)  // 建立反向引用
  }
  mod.importedModules = new Set(resolvedImports)

  // 2. 清理不再需要的引用
  prevImports.forEach((dep) => {
    if (!mod.importedModules.has(dep)) {
      dep.importers.delete(mod)
      if (!dep.importers.size) {
        noLongerImported.add(dep)  // 可被裁剪
      }
    }
  }

  // 3. 更新 HMR 接受信息
  mod.acceptedHmrDeps = new Set(resolvedAccepted)
  mod.acceptedHmrExports = acceptedExports
  mod.importedBindings = importedBindings
  mod.isSelfAccepting = isSelfAccepting
}
```

### 4.4 双向图在 HMR 边界判定中的作用

**向上查找接受边界**（`server/hmr.ts:768-855`）：

```typescript
function propagateUpdate(node, traversedModules, boundaries, currentChain) {
  // 1. 检查当前节点是否接受
  if (node.isSelfAccepting) → 边界

  // 2. 遍历所有 importers（通过 importers Set 向上遍历
  for (const importer of node.importers) {
    // 检查 importer 是否接受此依赖
    if (importer.acceptedHmrDeps.has(node)) → 边界
    // 递归继续向上
    propagateUpdate(importer, traversedModules, boundaries, subChain)
  }
}
```

**失效传播**（`server/moduleGraph.ts:166-234`）：

```typescript
invalidateModule(mod, seen, timestamp, isHmr) {
  // 1. 标记模块失效
  mod.transformResult = null

  // 2. 向上传播失效到 importers
  mod.importers.forEach((importer) => {
    if (!importer.acceptedHmrDeps.has(mod)) {
      // 未接受此依赖的 importer 也需要失效
      this.invalidateModule(importer, seen, timestamp, isHmr)
    }
  })
}
```

**关键作用总结**：

1. **快速定位**：通过 `fileToModulesMap` 快速找到文件对应的所有模块
2. **向上遍历**：`importers` 实现反向遍历，找到 HMR 边界
3. **失效传播**：双向引用确保变更正确传播到所有受影响模块
4. **循环检测**：通过链式结构检测循环导入

---

## 总结

Vite 的核心设计：

1. **HMR**：基于 ModuleGraph 双向图的边界判定 + WebSocket 实时通信 + 浏览器端动态 import
2. **插件系统**：Rollup 兼容的插件容器，支持 hookFirst/hookSequential/hookParallel 策略
3. **依赖预构建**：esbuild/rolldown 快速扫描 + 打包 + 智能缓存
4. **ModuleGraph**：双向引用关系图，支撑 HMR 和缓存机制的核心数据结构
