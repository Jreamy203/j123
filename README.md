# 荒野回声 · WILDLANDS

一款打开网页即可游玩的单人第一人称生存射击游戏。使用原生 HTML、CSS、JavaScript 和 Three.js（CDN），不需要构建步骤、不需要安装依赖，也不需要后端。

## 开始游戏

直接用浏览器打开 `index.html` 即可。Three.js 通过 CDN 加载，需要联网。也可以把本目录部署到任何静态网页主机，例如 GitHub Pages、Netlify 或 Cloudflare Pages。

## 操作

### 电脑
- `W A S D` 移动，鼠标转向瞄准
- 鼠标左键射击，`R` 换弹
- `Shift` 冲刺，`E` 拾取补给，`Esc` 暂停

### 手机／平板
- 左下虚拟摇杆移动，右半屏滑动转向
- 右下射击按键开火，附近出现补给时轻触拾取提示
- 左侧冲刺、右上换弹按钮；横屏操作空间更大

## 游戏内容

- 程序生成的荒岛战场、森林、建筑、掩体和微缩战区地图
- 12 名会巡逻、追踪、躲避掩体并反击的敌人
- 突击步枪、命中判定、头部伤害、弹药与自动换弹
- 可拾取急救包、护甲板和枪械弹药
- 逐步收缩的安全区、生命与护甲系统、胜负及战绩统计
- 键鼠、触控摇杆和横竖屏自适应布局

## 项目文件

- `index.html`：界面、HUD 和页面结构
- `style.css`：桌面及移动端样式
- `game.js`：Three.js 场景、AI、武器、规则与输入

## 发布到 GitHub Pages

创建一个 GitHub 仓库，将这三个文件放在仓库根目录，进入仓库 **Settings → Pages**，将 **Build and deployment** 设为 **Deploy from a branch**，选择 `main` 和 `/(root)` 后保存。GitHub Pages 会自动发布游戏主页。发布网址通常为 `https://<用户名>.github.io/<仓库名>/`；GitHub Pages 的源仓库须允许 Pages 发布。
