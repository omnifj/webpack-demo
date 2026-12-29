# Webpack 前端工程化实习项目

这是一个面向前端实习生的教学型仓库：从最小可运行的 Webpack 配置出发，随着真实开发需求逐步加入 Loader、Plugin、Babel、ESLint、Prettier、TypeScript、React、Git 钩子和多入口构建。

它不是只展示“最终版配置”的模板项目。仓库保留了完整的演进提交，希望学习者通过对比每一次变更，回答三个问题：

1. 没有这个工具时，开发会遇到什么问题？
2. 这个工具处在构建链路的哪一环，具体解决什么问题？
3. 引入之后如何验证，它又有什么边界？

## 快速开始

环境建议使用当前 Node.js LTS 与 pnpm。本文在 Node.js 24.24.0、pnpm 12.30.1 下验证。

> 仓库同时存在 `package-lock.json` 和 `pnpm-lock.yaml`。近期新增的 commitlint、husky、lint-staged 只同步到了 `pnpm-lock.yaml`，`package-lock.json` 已落后。因此本项目的安装和运行统一以 pnpm 为准，请不要在同一个工作区混用 npm 与 pnpm。

```bash
pnpm install
pnpm dev
```

开发服务器默认运行在 <http://localhost:3000>，并会自动打开浏览器。常用页面如下：

| 页面     | 开发环境地址                                  |
| -------- | --------------------------------------------- |
| 主应用   | <http://localhost:3000/>                      |
| 任务首页 | <http://localhost:3000/home.html>             |
| 任务 1   | <http://localhost:3000/task/task1/index.html> |
| 任务 2   | <http://localhost:3000/task/task2/index.html> |

生产构建与独立任务构建：

```bash
# 完整构建：主应用 + 所有任务 + home.html
pnpm build

# 只构建 task1，产物输出到 dist/task/task1
pnpm build --path=task1

# 同理可构建 task2
pnpm build --path=task2
```

完整构建后可在 `dist/home.html` 查看两个任务的聚合演示页，建议通过静态文件服务器访问 `dist`，而不是直接用 `file://` 打开，以避免浏览器对本地文件加载的限制。

### 常用脚本

| 命令                      | 作用                                                                  |
| ------------------------- | --------------------------------------------------------------------- |
| `pnpm dev`                | 启动开发服务器：`NODE_ENV=development`、热更新、自动打开 3000 端口    |
| `pnpm build`              | 通过 `config/build.js` 执行完整生产构建                               |
| `pnpm build --path=task1` | 只构建指定任务；`--path task1` 写法同样支持                           |
| `pnpm lint`               | 使用 ESLint 检查 `src`                                                |
| `pnpm lint:fix`           | 自动修复可修复的 ESLint 问题                                          |
| `pnpm format`             | 使用 Prettier 格式化整个项目，可能产生较大 diff，提交前请检查改动范围 |
| `pnpm prepare`            | 安装依赖时由生命周期自动执行，用于安装 Husky Git 钩子                 |

## 目录结构

```text
.
├─ config/
│  ├─ webpack.common.js       # 入口、输出、Loader、资源规则、HTML 插件
│  ├─ webpack.dev.js          # 开发环境：style-loader、devServer、ESLint 插件
│  ├─ webpack.prod.js         # 生产环境：抽离 CSS、压缩、分包
│  └─ build.js                # 解析 --path，校验任务并启动生产构建
├─ public/
│  ├─ index.html              # 主应用 HTML 模板
│  └─ home.html               # 任务聚合首页，通过 iframe 嵌入各任务
├─ src/
│  ├─ index.tsx               # 主应用入口
│  ├─ App.tsx                 # 主页面：卡片、复制水印、截图水印、交互限制
│  ├─ math.js                 # 展示未被引用的导出如何被 Tree Shaking 移除
│  ├─ assets/                 # 图片等静态资源
│  ├─ components/
│  │  └─ ProfileRevealCard/   # 可复用卡片组件，含独立说明文档
│  ├─ hooks/                  # 复制水印、截图水印、交互限制
│  └─ task/
│     ├─ task1/               # React 计数器
│     └─ task2/               # React 待办清单
├─ .husky/commit-msg          # 提交信息校验钩子
├─ babel.config.js            # preset-env / TypeScript / React
├─ eslint.config.js           # ESLint 扁平配置
├─ .prettierrc                # Prettier 格式约定
├─ commitlint.config.js       # Conventional Commits 规则
├─ tsconfig.json              # TypeScript 编译与类型配置
└─ package.json               # 依赖、脚本、lint-staged、sideEffects
```

## 从提交历史学工程化

运行下面的命令可以按时间顺序查看整条学习路线：

```bash
git log --reverse --oneline
```

| 顺序 | 提交      | 阶段               | 引入的能力与教学重点                                                                                    |
| ---- | --------- | ------------------ | ------------------------------------------------------------------------------------------------------- |
| 1    | `9a2c583` | 初始化项目         | 建立 npm 项目、依赖和忽略规则，准备一个干净的实验场。                                                   |
| 2    | `a5f0c86` | 最基础打包         | 配置 `mode`、`entry`、`output`、`clean`，理解 Webpack 从入口出发构建依赖图并输出 bundle。               |
| 3    | `006ec1b` | HTML 自动注入      | 使用 `HtmlWebpackPlugin` 生成 HTML，并自动注入打包后的 JS，不再手动维护 `<script>`。                    |
| 4    | `73ab396` | CSS 加载器         | 使用 `css-loader` 解析 CSS 依赖，使用 `style-loader` 在开发时注入 `<style>`；体会 Loader 从右向左执行。 |
| 5    | `a0ca8f7` | CSS 抽离           | 生产构建使用 `MiniCssExtractPlugin` 输出独立 CSS 文件，理解抽离样式对缓存和加载的意义。                 |
| 6    | `b0fd81e` | 跨平台脚本         | 引入 `cross-env`，让设置 `NODE_ENV` 的脚本在 Windows、macOS、Linux 上行为一致。                         |
| 7    | `a01107e` | 开发/生产环境分离  | 拆分为 `common`、`dev`、`prod` 三份配置，用 `webpack-merge` 复用公共部分。                              |
| 8    | `ac3824a` | 静态图片资源       | 使用 Webpack 5 内置的 `asset/resource` 输出图片并返回最终 URL；字体资源采用相同思路。                   |
| 9    | `7016d44` | Babel 转译         | 接入 `babel-loader` 与 `@babel/preset-env`，把现代 JavaScript 转译为面向目标浏览器的代码。              |
| 10   | `a557d59` | ESLint 与 Prettier | ESLint 负责代码质量检查，Prettier 负责格式统一；理解“静态检查”和“格式化”是两件不同的事。                |
| 11   | `2eba9fc` | 配置注释           | 为 Webpack 配置补充说明，把配置当成团队可读、可维护的文档。                                             |
| 12   | `c834b7b` | Tree Shaking       | 在生产模式下启用压缩与分包，配合 `sideEffects`、保留 ES Module，理解“未使用的导出如何被删除”。          |
| 13   | `bcd0d62` | TypeScript         | 接入 `@babel/preset-typescript`、`tsconfig.json` 和 TypeScript ESLint 解析器，入口从 JS 迁移到 TS。     |
| 14   | `8dba075` | React              | 接入 `react`、`react-dom` 与 JSX 自动运行时，用 `createRoot` 挂载应用；此阶段开始引入 pnpm lockfile。   |
| 15   | `c71f0e3` | 组件化             | 编写 `ProfileRevealCard`，练习组件拆分、同目录样式、Props 与交互；CSS 在开发时注入、生产时抽离。        |
| 16   | `29c9ace` | 复制与截图水印     | 用自定义 Hook 封装 Clipboard、Canvas 和 DOM 副作用，练习 `useEffect` 的启用与清理。                     |
| 17   | `dc74e7d` | 常见交互禁用       | 通过捕获阶段事件监听和注入 CSS 禁用右键、拖拽、文本选择，并用 `allowSelector` 提供白名单。              |
| 18   | `06d3e75` | 提交与质量流程     | 接入 Husky、commitlint 校验提交信息，并配置 lint-staged；注意：当前只提交了 `commit-msg` 钩子。         |
| 19   | `5d2f7e5` | 任务演示与独立构建 | 动态扫描多任务入口，通过 `BUILD_TASK` 和 `--path` 支持独立构建，并增加 iframe 聚合首页。                |

推荐的学习方式不是只读 diff，而是每看一个提交就思考：**如果没有这次改动，前一步的项目会在哪个环节出问题？** 例如，没有 `HtmlWebpackPlugin` 时 HTML 如何找到带 hash 的脚本；没有 `css-loader` 和 `style-loader` 时，从 JS 中导入 CSS 为什么会失败。

## 工具链速查

| 关注点         | 工具                                                                     | 在本项目中的职责                                                          | 主要位置                                    |
| -------------- | ------------------------------------------------------------------------ | ------------------------------------------------------------------------- | ------------------------------------------- |
| 模块打包       | `webpack`、`webpack-cli`                                                 | 从入口递归分析依赖并输出产物                                              | `config/webpack.common.js`                  |
| 本地开发       | `webpack-dev-server`                                                     | 提供开发服务器与热更新，端口 3000                                         | `config/webpack.dev.js`                     |
| 配置复用       | `webpack-merge`                                                          | 合并公共配置与开发/生产差异                                               | `config/webpack.dev.js` 等                  |
| HTML 生成      | `html-webpack-plugin`                                                    | 以模板生成 HTML，自动注入对应入口的 JS/CSS                                | `config/webpack.common.js`                  |
| CSS 解析       | `css-loader`                                                             | 把 CSS 及其依赖解析成 Webpack 可处理的模块                                | 开发/生产配置                               |
| 开发样式注入   | `style-loader`                                                           | 运行时把 CSS 写入 `<style>`，支持样式热更新                               | `config/webpack.dev.js`                     |
| 生产样式抽离   | `mini-css-extract-plugin`                                                | 把 CSS 提取为独立文件，并接入 contenthash                                 | `config/webpack.prod.js`                    |
| 静态资源       | Webpack 5 `asset/resource`                                               | 图片、字体等输出为独立文件，文件名带 hash                                 | `config/webpack.common.js`                  |
| 语法转译       | `babel-loader`、`@babel/preset-env`、`preset-typescript`、`preset-react` | 转译现代 JS、移除 TS 类型、转换 JSX                                       | `babel.config.js`                           |
| 代码检查       | ESLint、`eslint-webpack-plugin`                                          | 命令行检查，以及开发编译时反馈问题                                        | `eslint.config.js`、`webpack.dev.js`        |
| 代码格式化     | Prettier                                                                 | 按统一规则重写代码风格                                                    | `.prettierrc`、`.prettierignore`            |
| 类型体系       | TypeScript                                                               | 提供类型语法、编辑器提示与 `tsconfig.json`                                | `tsconfig.json`、`src`                      |
| 视图层         | React、React DOM                                                         | 组件化渲染与 Hooks                                                        | `src/App.tsx`、`src/task`                   |
| 提交规范       | Husky、commitlint                                                        | 在 `commit-msg` 阶段校验提交信息                                          | `.husky/commit-msg`、`commitlint.config.js` |
| 暂存区自动修复 | lint-staged                                                              | 配置已写入 `package.json`，但目前没有接入 pre-commit 钩子，尚不会自动运行 | `package.json`                              |
| 构建优化       | Webpack 生产模式、`optimization`                                         | 压缩、分包、Tree Shaking、长缓存 hash                                     | `config/webpack.prod.js`                    |

### 三个容易混淆的概念

- **Loader**：处理“单个文件如何进入依赖图”。例如 `babel-loader` 转换 JS/TSX，`css-loader` 解析 CSS，`style-loader` 把样式注入页面；同一组规则中从右向左执行。
- **Plugin**：参与更完整的构建生命周期，处理 Loader 不方便完成的工作。例如生成 HTML、抽离 CSS、反馈 ESLint 结果。`MiniCssExtractPlugin` 同时提供 Loader 和 Plugin，因此会出现在两处配置中。
- **优化能力**：在生产模式下分析模块图。Tree Shaking 依赖 ES Module、`sideEffects` 声明和压缩器，不是单独安装的“Tree Shaking 插件”；`splitChunks` 则把公共依赖拆成可复用的 chunk。

## 构建配置怎么读

两条主流程可以先记成：

```text
pnpm dev
  → cross-env 设置 NODE_ENV=development
  → webpack serve --config config/webpack.dev.js
  → webpack-merge 合并 common 与 dev

pnpm build
  → node config/build.js
  → 解析 --path、校验任务
  → 启动 webpack-cli，设置 NODE_ENV=production 和 BUILD_TASK
  → webpack-merge 合并 common 与 prod
```

### 公共配置 `webpack.common.js`

- **入口与输出**：完整构建时入口包含主应用 `main` 和每个 `task/<任务名>/index`；指定任务构建时只保留目标入口。输出目录相应为 `dist` 或 `dist/task/<任务名>`，`clean: true` 负责清理当前输出目录。
- **资源命名**：JS 与 CSS 使用 `[contenthash]`，只有文件内容变化时 hash 才变化，便于浏览器长期缓存；图片、字体由 `assetModuleFilename` 统一输出到 `assets/`。
- **模块规则**：JS/JSX/TS/TSX 交给 Babel；图片和字体使用 `asset/resource`；可省略的导入后缀由 `resolve.extensions` 控制。
- **HTML 生成**：完整构建会生成主页面、每个任务页面和 `home.html`；指定任务构建只生成该任务的 `index.html`。

### 开发配置 `webpack.dev.js`

使用 `mode: 'development'` 和 `cheap-module-source-map`；CSS 使用 `style-loader` + `css-loader`，改动后可通过开发服务器热更新；同时启用 `ESLintPlugin`，在编译时反馈 `src` 下的检查结果。

### 生产配置 `webpack.prod.js`

使用 `mode: 'production'` 和完整 `source-map`；CSS 交给 `MiniCssExtractPlugin` 抽离；开启 `minimize` 和 `splitChunks`（`chunks: 'all'`），把 React 等公共依赖拆成独立 chunk，配合 contenthash 做缓存。

## 多任务与独立构建

`src/task` 下的每个一级目录都会被自动识别为一个任务，不需要在配置里逐个手工注册。

- **完整构建**：`pnpm build` 同时构建主应用和所有任务，生成 `dist/home.html`、`dist/task/task1/index.html`、`dist/task/task2/index.html` 等文件。
- **独立构建**：`pnpm build --path=task1` 只打包 `task1`，输出到 `dist/task/task1`，并复制 `public/home.html` 到 `dist/home.html`。
- **清理范围**：独立构建只清理目标任务的输出目录，不会删除其他任务；完整构建会清理整个 `dist`。
- **首页限制**：`home.html` 是静态页面，目前固定列出 `task1` 和 `task2`。在全新环境中只独立构建 `task1` 时，首页中 `task2` 的 iframe 没有产物；需要先完整构建，或把两个任务都构建出来。新增任务后，也要手动在 `home.html` 中增加对应面板。

新增一个任务的步骤：

1. 创建 `src/task/task3/index.html`，确保页面内有挂载节点，例如 `<div id="app"></div>`。
2. 创建 `src/task/task3/index.tsx`，从该节点挂载 React 应用，并在入口中导入自己的样式。
3. 运行 `pnpm dev` 验证页面，或运行 `pnpm build --path=task3` 验证独立构建。
4. 如果希望在任务首页展示，在 `public/home.html` 中补充一个 iframe。

## 当前页面与功能

| 页面     | 功能                                                                                                                                                |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| 主应用   | 展示 `ProfileRevealCard` 卡片：鼠标移入时出现跟随光标的圆形光圈，双击切换中英文状态并播放扩散过渡；同时演示复制水印、截图水印和右键/拖拽/选择限制。 |
| 任务 1   | React 计数器，演示 `useState` 的加减、重置与函数式更新。                                                                                            |
| 任务 2   | React 待办清单，演示受控表单、列表渲染、添加、删除与空状态。                                                                                        |
| 任务首页 | 通过两个 iframe 同时预览任务 1 和任务 2。                                                                                                           |

主应用中的三个自定义 Hook：

| Hook                     | 行为                                                                                          |
| ------------------------ | --------------------------------------------------------------------------------------------- |
| `useCopyWatermark`       | 监听 `copy` 事件，在复制的文本末尾追加水印；默认跳过输入框和可编辑元素。                      |
| `useScreenshotWatermark` | 用 Canvas 绘制平铺水印并覆盖在页面上，`pointer-events: none` 不阻挡操作，窗口尺寸变化时重绘。 |
| `useDisableInteraction`  | 拦截右键菜单、拖拽，并注入 `user-select: none`；`allowSelector` 可保留指定区域的正常交互。    |

这些 Hook 用来练习浏览器事件、Canvas 和 React 副作用的管理。页面上的限制只能提高复制或截图成本，不能作为真正的安全措施，也不能阻止开发者工具或外部截图。卡片组件的完整 Props 说明见[组件文档](./src/components/ProfileRevealCard/README.md)。

## 代码规范与生命周期

### ESLint 与 Prettier

- ESLint 检查潜在错误和代码质量问题，开发时由 `eslint-webpack-plugin` 反馈，也可以执行 `pnpm lint`。
- Prettier 只处理格式约定，例如单引号、分号、行宽和缩进，配置文件为 `.prettierrc`。
- 两者职责不同：格式化不能替代静态检查，静态检查也不应负责所有排版细节。

### 提交规范

项目使用 Conventional Commits，允许的类型为：

```text
feat  fix  docs  style  refactor  test  chore  perf
```

提交格式为 `<type>(可选 scope): <subject>`，例如：

```text
feat: 新增任务演示与独立构建
chore: 将格式化与lint集成到生命周期
```

安装依赖后，`prepare` 会安装 Husky 钩子；提交时由 `.husky/commit-msg` 调用 commitlint 校验提交信息，不符合格式的提交会被拒绝。

## 已知边界与延伸练习

当前仓库仍保留了几个可以继续完善的地方，适合作为下一轮练习：

1. **补齐 pre-commit 自动化**：`package.json` 已经配置 lint-staged，但仓库中没有 `.husky/pre-commit`，所以暂存文件的 ESLint 修复和 Prettier 格式化不会在提交时自动执行。可新增该钩子来运行 lint-staged，并验证只处理暂存文件。
2. **让 TypeScript 真正做类型检查**：目前只是用 Babel 移除类型并生成代码，`pnpm build` 不做类型检查，也没有 `typecheck` 脚本。可以补充 `tsc --noEmit` 或类型检查插件，并调整 `tsconfig.json` 的模块解析策略以匹配打包器。
3. **完善 ESLint 规则集**：当前 ESLint 使用 TypeScript 解析器，但没有启用 `@typescript-eslint` 的推荐规则；`@babel/eslint-parser` 和 `eslint-config-prettier` 已安装但未接入配置。可以补齐这两部分，并比较接入前后的检查结果。
4. **统一包管理器与 lockfile**：确定使用 pnpm 后，可以清理旧的 `package-lock.json`，或重新生成一份与当前 `package.json` 一致的锁文件，避免同事误用 npm 安装出不完整的依赖。
5. **继续扩展任务系统**：尝试新增 `task3`，再增加一个支持多任务筛选的首页或根据任务目录自动生成首页，比较“静态首页”和“自动生成首页”的维护成本。

## 建议的阅读方式

1. 先用 `pnpm dev` 打开主应用和两个任务，知道最终形态。
2. 用 `git log --reverse --oneline` 找到每次提交，再用 `git show <提交号>` 只看一个提交的改动。
3. 对照本文的提交表，从“最基础打包”一路读到“任务演示与独立构建”。
4. 每引入一个工具就做一次小验证：改坏一处代码看检查是否生效、删除一个样式看 Loader 的作用、查看 `dist` 中 hash 与 chunk 的变化。
5. 最后完成“已知边界与延伸练习”，把自动化和类型检查补齐。
