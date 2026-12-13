# MOTO RUSH · 水上摩托竞速（浏览器 3D 版）

一款用 **Three.js r149** 从零手写、打开浏览器即玩的 3D 水上摩托竞速游戏。
无需安装、无需构建，双击 `index.html` 或部署到 GitHub Pages 即可开玩。

> 本仓库为 **HTML / WebGL 版本**；玩法、物理参数、水面效果均移植自原 Unity 工程。

[![play](https://img.shields.io/badge/▶_Play_Now-game.html-00d4ff?style=for-the-badge)](game.html)

---

## ✨ 特性

### 🌊 动态水面
- 4 组 **Gerstner 波**（顶点位移 + 逐像素解析法线）
- **菲涅尔天空反射** + 太阳高光 + 深浅水配色
- 岸边泡沫、水面雾化、相机跟随的无限水面网格
- 摩托尾迹（ribbon 几何）与飞溅水花（GPU 投影粒子）

### 🛥️ 载具物理
- **4 点浮力** + 滑行升力，真实吃水与起伏
- 油门 / 转向 / 侧倾联动，高速漂移（阈值约 9 m/s）
- 波浪起跳（wave launch）与落水冲击水花
- 极速约 **71 km/h**，1/120 子步稳定积分

### 🚦 竞速系统
- Catmull-Rom 中心线赛道，10 个顺序浮标检查点
- 圈数 / 单圈计时 / 最佳圈速 / 实时名次
- 起终点门、下一目标光束、发车位

### 🤖 3 台 AI
- 前视路径点跟随 + 邻车避障
- **橡皮筋难度**（落后提速、领先收油）
- 简单 / 普通 / 困难三档，卡住自动倒车

### 🎮 体验
- 第三人称跟随相机（平滑、速度 FOV、转向侧移）
- HUD：km/h · 圈数 · 时间 · 最佳 · 名次
- 主菜单 → 倒计时 → 比赛 → 结算 完整流程
- WebAudio 合成引擎声、水噪、水花、提示音

---

## 🎮 操作

| 动作 | 键位 |
|---|---|
| 油门 / 倒车 | `W` `S` 或 `↑` `↓` |
| 转向 | `A` `D` 或 `←` `→` |
| 漂移 | `Space` |
| 暂停 | `Esc` |

---

## 🚀 快速开始

### 方式一：直接打开
```
双击 index.html
```
> 所有资源均为相对路径，`file://` 即可运行；localStorage 在本地可能受限（已 try/catch 包裹，不影响游玩）。

### 方式二：本地服务器
```bash
# 任选其一
npx serve .
python -m http.server 8080
```
浏览器访问 `http://localhost:8080`。

### 方式三：GitHub Pages
将本仓库推到 GitHub，在 **Settings → Pages** 中选择 `main` 分支 `/ (root)`，即可通过 `https://<用户名>.github.io/<仓库名>/` 访问。

---

## 📁 目录结构

```
.
├── index.html          介绍 / 落地页（GitHub Pages 入口）
├── game.html           游戏本体
├── css/
│   ├── style.css       游戏 HUD / 菜单样式
│   └── landing.css     落地页样式
├── js/
│   ├── lib/three.min.js   Three.js r149（本地化，离线可用）
│   ├── waves.js         WaveField：4 组 Gerstner 波（CPU 采样 + GPU 参数）
│   ├── physics.js       JetSkiPhysics：4 点浮力、升力、漂移、起跳
│   ├── particles.js     SprayParticles + WakeTrail（水花 / 尾迹）
│   ├── water.js         水面 Shader、SkySphere、颜色管线（sRGB + ACES）
│   ├── track.js         赛道中心线、检查点、浮标、岛屿
│   ├── vehicle.js       Scooter：物理 + 视觉 + 喷雾 + 尾迹 + 假阴影
│   ├── ai.js            AIPilot：路径跟随、避障、橡皮筋、倒车
│   ├── audio.js         WebAudio 合成音效
│   └── game.js          主循环、状态机、HUD、相机、AI 生成
└── README.md
```

---

## ⚙️ 关键参数

| 参数 | 值 | 位置 |
|---|---|---|
| 极速 | ~70.8 km/h | `physics.js` |
| 漂移阈值 | 9 m/s | `physics.js` |
| 圈数 | 2 | `game.js` |
| 重力 | 22 | `physics.js` |
| 子步 | 1/120 | `game.js` |
| AI 极速（简/普/困） | 53.3 / 58.3 / 62.6 km/h | `ai.js` |
| 水面网格 | 900m / 200² | `water.js` |

所有可调参数集中在各文件顶部常量，便于二次调校。

---

## 🧩 技术栈

- **Three.js r149**（经典脚本非模块，零依赖）
- 自定义 GLSL Shader（水面 / 粒子 / 尾迹）
- WebAudio API（程序化音效，无音频文件）
- 纯前端，无构建工具、无后端

---

## 🖼️ 截图

> 运行后在游戏画面截图，可替换此处占位。

![screenshot](https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=jet%20ski%20racing%20on%20tropical%20lagoon%2C%20sunny%2C%20ocean%20waves%2C%20low%20poly%203D%20render%2C%20vibrant%20blue%20water%2C%20cinematic&image_size=landscape_16_9)

---

## 🤝 贡献

欢迎提交 Issue 与 Pull Request。
若你调整了手感或水面参数，欢迎在 PR 中附上录屏与改动说明。

---

## 📄 许可

[MIT License](LICENSE) © MOTO RUSH

Three.js 遵循其自身的 [MIT License](https://github.com/mrdoob/three.js/blob/dev/LICENSE)。
