# 像素飞船突击

一款浏览器像素风飞船射击游戏。玩家需要驾驶飞船躲避敌机和陨石，收集强化道具，在不断加快的波次中尽量获得更高分数。

## 在线试玩

游戏链接：https://magical-sfogliatella-b41164.netlify.app/

## 玩法说明

- 击落敌机、摧毁障碍物可以获得分数。
- 分数越高，敌人波次越快，挑战会逐步升级。
- 收集道具可以恢复生命或切换强化武器。
- 生命归零后游戏结束，并记录最高分。

## 操作方式

桌面端：

- `WASD` 或方向键：移动飞船
- 空格键：射击
- `1` 至 `4`：切换武器
- `P`：暂停或继续
- 鼠标或触控板拖动：辅助控制移动

移动端：

- 左侧虚拟摇杆：移动飞船
- 右侧按钮：开火
- 武器按钮：切换当前武器

## 本地运行

项目是静态网页游戏，可以直接打开 `index.html` 游玩。也可以使用内置 Node.js 静态服务器运行：

```bash
node server.js
```

默认访问地址：

```text
http://127.0.0.1:8765
```

## 项目结构

```text
.
├── assets/
│   ├── KENNEY_LICENSE.txt
│   ├── ships_packed.png
│   └── tiles_packed.png
├── index.html
├── server.js
└── README.md
```

## 素材说明

游戏素材来自 Kenney Pixel Shmup 资源包，授权信息见 `assets/KENNEY_LICENSE.txt`。
