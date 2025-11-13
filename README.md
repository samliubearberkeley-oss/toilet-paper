# Toilet Paper Scrolling Animation

一个交互式的厕纸滚动动画应用，使用 HTML5 Canvas 和 EaselJS 构建。

## 功能特性

- 🎨 流畅的厕纸滚动动画
- 🖱️ 鼠标拖拽控制
- 🎹 键盘快捷键支持
- 🎡 鼠标滚轮控制
- 💾 Cookie 保存状态（可选）

## 使用方法

### 本地运行

1. 启动本地服务器：
```bash
python3 -m http.server 8000
```

2. 在浏览器中打开：
```
http://localhost:8000/html/index.html
```

### 交互控制

- **鼠标拖拽**：拖动鼠标滚动厕纸
- **鼠标滚轮**：滚动鼠标滚轮控制速度
- **↑/↓ 键**：滚动厕纸
- **Shift + ↑/↓**：自动滚动
- **双击**：当厕纸用完时重置到满卷

## 技术栈

- HTML5 Canvas
- EaselJS 0.8.2
- 原生 JavaScript

## 文件结构

```
.
├── html/
│   ├── index.html      # 主 HTML 文件
│   ├── Config.js       # 配置文件
│   ├── Piece.js        # 主要逻辑
│   ├── Util.js         # 工具函数
│   └── libs.min.js     # EaselJS 库
├── index.html          # 重定向页面
└── README.md           # 说明文档
```

## 许可证

MIT License

