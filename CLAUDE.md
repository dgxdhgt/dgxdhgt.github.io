# CLAUDE.md

本文件为 Claude Code（claude.ai/code）在此仓库中操作时提供指引。

## 项目概览

刘宇轩（Liu Yuxuan）的个人简历网站，中国科学技术大学本科生。纯 HTML/CSS/JavaScript 构建——无构建工具、无框架、无依赖。

## 快速启动

静态站点，直接在浏览器中打开 `index.html`：

```bash
start index.html
```

无需构建步骤、包管理器或服务端。

## 代码架构

### 文件

| 文件 | 作用 |
|------|------|
| `index.html` | 单页布局，平滑滚动导航。板块：首页、关于我、教育背景、项目经验、获奖证书、联系方式、页脚。使用 Font Awesome 6.5.0 图标。 |
| `style.css` | 全部样式，包含 CSS 自定义属性（设计令牌）、响应式断点（900px、680px）、动画（浮动、弹跳）、毛玻璃导航栏。 |
| `script.js` | 纯 JS：汉堡菜单切换、导航栏滚动阴影、Intersection Observer 实现淡入上移动画、页脚年份自动更新。 |

### CSS 设计令牌

定义在 `style.css` 的 `:root` 中：

- `--primary` / `--primary-dark` / `--primary-light` — 蓝色主色调（#2563eb 系列）
- `--bg-dark` / `--bg-card` / `--bg-section` — 背景层次
- `--text-dark` / `--text-light` / `--text-muted` — 文字颜色
- `--shadow` / `--shadow-hover` — 卡片阴影
- `--radius` / `--radius-sm` — 圆角大小
- `--transition` — 标准 0.3s 缓动

### 响应式策略

- 最大宽度容器：1100px
- 3 列网格 → 900px 时变为 2 列 → 680px 时变为 1 列
- 首页 Hero 区域在大屏时为左右并排，移动端切换为居中的 column-reverse 布局
- 导航栏在 680px 以下折叠为汉堡菜单

### 关键交互

- 滚动触发的淡入动画（Intersection Observer，目标元素：`.about-card`、`.timeline-item`、`.project-card`、`.award-item`、`.contact-item`）
- 卡片行错开动画延迟（每项 0.1s）
- 导航栏毛玻璃背景与滚动阴影
- 页脚年份通过 JS 自动更新

## 常见任务

- **修改个人信息**：编辑 `index.html` — 姓名、联系方式、教育详情、项目、奖项
- **更改主题色**：修改 `style.css` 中 `:root` 内的 CSS 变量
- **添加新板块**：在 `index.html` 中创建 HTML，在 `style.css` 中添加样式，如有需要将动画目标类名加入 `script.js` 的 Intersection Observer 查询中
- **更新简历**：替换 `刘宇轩简历.pdf` 为新的 PDF 文件