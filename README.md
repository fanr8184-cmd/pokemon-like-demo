# 宝可梦-like Demo

一个基于 HTML5 Canvas + 原生 JavaScript 的轻量回合制 RPG 小游戏。主题是保险公司核保流程的恶搞：玩家在大地图上探索、捕捉怪兽、挑战 BOSS「琼斯顾」。

## 在线游玩

直接在浏览器打开 `index.html`，或运行本地服务器：

```bash
node server.js
```

然后访问 http://localhost:8081。

## 操作

- **WASD / 方向键**：移动
- **鼠标点击**：战斗菜单、商店购买

## 特色

- 大地图探索：草丛、城镇、商店、回血点、虫洞传送门
- 回合制战斗：技能、BUFF、药水、捕捉
- 隐藏彩蛋 BOSS：西门宋
- 最终 BOSS 琼斯顾「两核形态」二阶段变身

## 文件结构

```
.
├── index.html   # 完整游戏（单文件）
├── server.js    # 本地 HTTP 服务器
└── README.md
```

## 技术栈

- 原生 JavaScript（ES6+）
- HTML5 Canvas
- Node.js（仅用于本地服务器）

## License

MIT
