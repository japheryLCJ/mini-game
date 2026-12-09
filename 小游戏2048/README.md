# 2048 · 数字方阵

一个纯前端的 2048 小游戏。没有后端、没有构建步骤、没有第三方依赖，把文件放到 GitHub Pages 就能直接访问。

## 技术栈

- HTML5
- CSS3（Grid、容器查询、动画）
- 原生 JavaScript（ES2020+）

选择原生方案的原因：项目体量小、逻辑明确，静态文件可以直接托管；不需要 Node.js、打包器或服务器，长期维护成本最低。游戏状态和战绩只保存在浏览器本地。

## 已实现玩法

- 4 × 4 棋盘，开局随机摆放一个 2 和一个 4。
- 支持鼠标拖拽、触屏滑动、方向键和 WASD。
- 所有方块朝滑动方向移动，遇到相同数字时合并，合并值计入分数。
- 每次有效滑动后，在空格中随机生成一个 2。
- 合成 2048 时弹出胜利提示，可以选择继续游戏。
- 棋盘填满且不存在可合并的相邻方块时游戏结束。
- 当前分数、历史最高分实时记录。
- 最近 100 局的对局记录保存在 `localStorage`，刷新页面后仍会保留。
- 响应式布局，适配桌面和手机。

## 本地运行

直接用 VS Code 打开项目文件夹，任选一种方式：

1. 双击 `index.html` 用浏览器打开；
2. 在 VS Code 中安装 Live Server 插件，右键 `index.html` 选择 **Open with Live Server**；
3. 在项目目录执行 `python -m http.server 8000`，然后访问 `http://localhost:8000`。

不需要安装任何 npm 依赖。

## 部署到 GitHub Pages

1. 新建一个 GitHub 仓库，把 `index.html` 和 `README.md` 放到仓库根目录。
2. 提交并推送到 `main` 分支。
3. 打开仓库的 **Settings → Pages**。
4. 在 **Build and deployment** 中选择 **Deploy from a branch**。
5. 分支选择 `main`，目录选择 `/(root)`，保存。
6. 等 GitHub 构建完成后，访问 `https://<你的用户名>.github.io/<仓库名>/`。

因为项目只有静态文件，不需要配置 GitHub Actions，也不需要后端环境。

## 数据说明

- 最高分存储键：`game2048.bestScore.v1`
- 战绩存储键：`game2048.history.v1`
- 数据只存在当前浏览器的 `localStorage` 中，不会上传，也不会跨设备同步。
- 最多保留最近 100 局已结束的对局。

## 文件结构

```text
.
├── index.html   # 页面、样式和游戏逻辑（单文件，可直接部署）
└── README.md
```

## 自定义

页面配色集中在 `index.html` 顶部的 `:root` CSS 变量中：

```css
--paper: #e9f0e7;   /* 页面底色 */
--ink: #123a38;     /* 主文字色 */
--board: #153f3c;   /* 棋盘底色 */
--coral: #e96545;   /* 强调色 */
--lemon: #f2c94c;   /* 高亮色 */
```

方块颜色可以在 `.tile--v2` 到 `.tile--v2048` 的样式中分别调整。
