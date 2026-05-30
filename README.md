# 坦克大战 (Tank Battle)

一个使用纯 HTML5 Canvas 和 JavaScript 实现的经典坦克大战游戏。

## 🎮 游戏操作

| 按键 | 功能 |
|------|------|
| ↑ ↓ ← → | 移动坦克 |
| W A S D | 移动坦克（备选） |
| 空格 | 射击 |
| P | 暂停/继续 |

## 🎯 游戏特性

- **经典玩法**: 操控坦克消灭所有敌人，保护基地
- **多关卡**: 3个预设关卡，难度递增
- **可破坏地形**: 砖墙可被子弹摧毁，钢墙从第3关起可被玩家摧毁
- **敌人 AI**: 敌人会自主移动和射击，部分会追踪玩家
- **得分系统**: 每消灭一个敌人获得 100 分
- **生命系统**: 玩家有 3 条命，被击中后短暂无敌
- **粒子特效**: 爆炸和碰撞粒子效果
- **水域地形**: 坦克无法通过的水域

## 🚀 运行方式

直接在浏览器中打开 `index.html` 即可开始游戏。

```bash
# 或者使用任意 HTTP 服务器
python -m http.server 8000
# 然后访问 http://localhost:8000
```

## 📁 文件结构

```
├── index.html    # 游戏主文件（包含 HTML/CSS/JS）
└── README.md     # 项目说明
```

## 🛠️ 技术栈

- HTML5 Canvas
- 原生 JavaScript (ES6+)
- CSS3

---

🤖 Generated with [Claude Code](https://claude.com/claude-code)
