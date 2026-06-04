# 📝 Todo App · 待办事项应用

一款基于纯原生 HTML + CSS + JavaScript 实现的待办事项应用，数据持久化存储，响应式布局，支持手机与桌面端。

## ✨ 功能特性

| 功能 | 说明 |
|------|------|
| ➕ 添加任务 | 输入框输入内容，点击"添加"或按 Enter 键即可添加任务 |
| ✅ 完成任务 | 点击任务文字或左侧圆形按钮，切换完成状态（文字划线/取消划线） |
| 🗑️ 删除任务 | 点击每条任务右侧的 ✕ 按钮删除该任务（带删除动画） |
| 📊 数据统计 | 顶部实时显示"总计 X 项，未完成 Y 项" |
| 🔍 分类筛选 | 支持按"全部 / 未完成 / 已完成"筛选任务 |
| 💾 数据持久化 | 使用 `localStorage` 存储，刷新/关闭页面数据不丢失 |
| 📱 响应式布局 | 手机（≤480px）与桌面端均可正常显示使用 |

## 🚀 使用方法

直接在浏览器打开 `index.html` 即可，无需安装任何依赖。

```bash
# 克隆仓库
git clone https://github.com/<your-username>/project_1.git
cd project_1

# 直接用浏览器打开
open index.html       # macOS
start index.html      # Windows
```

## 🛠️ 技术栈

- **HTML5** — 语义化结构
- **CSS3** — 自定义变量、Flexbox 响应式布局、关键帧动画
- **JavaScript (ES6+)** — 原生 DOM 操作、事件监听、`localStorage` 持久化
- 无任何第三方框架或库依赖

## 📁 项目结构

```
project_1/
└── index.html    # 完整应用（HTML + CSS + JS 单文件）
└── README.md     # 项目说明
```

## 📸 功能预览

- 紫色主题 UI，卡片阴影设计
- 任务添加时带滑入动画
- 删除时带淡出位移动画
- 完成状态用实心圆形 + 勾标记

## 📄 License

[MIT](https://opensource.org/licenses/MIT) © 2026
