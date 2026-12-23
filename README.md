<div align="center">

# 🏮 深夜像素排档 · 终极版 v4.0

**原创高精度伪像素风 · 100% 离线自包含 · 零外网依赖的深夜大排档模拟经营游戏**

[![Play Online](https://img.shields.io/badge/🎮_立即在线试玩-GitHub_Pages-ff8a30?style=for-the-badge)](https://like-study1.github.io/midnight-pixel-stall/)
[![Version](https://img.shields.io/badge/Version-v4.0_终极版-ffd659?style=for-the-badge)](#)
[![Engine](https://img.shields.io/badge/Engine-Canvas_2D_%2F_Pure_ESM-5ee39a?style=for-the-badge)](#)
[![License](https://img.shields.io/badge/License-MIT-6cd9ff?style=for-the-badge)](./LICENSE)

<p>
  <a href="https://like-study1.github.io/midnight-pixel-stall/">
    <img src="./cover.png" alt="深夜像素排档终极版封面" width="300" />
  </a>
</p>

**[👉 点此直接开玩（支持手机竖屏 & 电脑宽屏）](https://like-study1.github.io/midnight-pixel-stall/)**

</div>

---

## ✨ v4.0 终极版核心特色

- **📱 手机 / 电脑双形态自适应**
  - **手机竖屏**：全屏像素画布 + 顶部精简快捷栏（改店名 / 挑战 / 存档 / 纪念图 / 设置），零遮挡游戏界面，支持添加到主屏幕离线畅玩；
  - **电脑宽屏**：居中像素排档主舞台 + 左右侧边栏（排档招牌自由改名与随机换名、模式切换、存档与换设备转移、今日营业动态、声音与画质设置、键盘操作说明、排档纪念图），支持一键「全屏游玩」。
- **🌃 四城动态光影与实时天气**：**海港老巷（萤火）→ 霓虹不夜街（细雨）→ 灯桥水乡夜（落樱）→ 云端江景天台（流星）**，随营业进度自然流转黄昏暮色、繁星深夜、午夜极深与破晓微光；升级 360×780 高精烘焙夜景与 211 枚无损像素精灵。
- **✋ 全手势 + 键盘双操作**：支持**拖动上菜**、**按住倒酒**、**滑动擦桌**，同时完整兼容轻松单击；电脑支持全套键盘快捷操作（`1-3` / `Q-Y` / `A-F` / `Z/X/C` / `Space` / `G` / `P`）与按键提示开关。
- **🍢 5 大菜系 · 20 道硬菜 + 5 款可升级饮品 + 深夜研发台**
  - 新增第 5 菜系「料理」（**暖锅关东煮**一锅三捞、爆汁玉子烧、酥炸天妇罗、寿喜肥牛锅）及 4 道常客羁绊隐藏私房菜；
  - 新增 **桂花酸梅汤** 与 **温热清酒壶**，支持吧台自由搭配与升级；
  - **深夜私房菜研发台**：5 主料 × 5 灵魂汤酱 × 4 点睛配料 = 100 种创意组合，支持自由起名并由全 8 名员工协作烹煮。
- **🔥 丰富局内与长线玩法**
  - **可选猛火颠勺**（亲手掌火 / 保持原样自由切换）、灵魂点料客制加码、老客趁热续单链（`×1.5 → ×2.5`）、自控满堂红大招、门口递试吃与敲钟吆喝、4 种深夜突发名场面；
  - **四幕美食大考 & 通关烟花庆典**（第 3 / 6 / 9 / 12 天）+ **每日全员同局 90 秒极限挑战**；
  - **午夜进货与传说金星**、**30 位食客 5 心羁绊手账**、**实景排档装潢与预设门头**、**旧分店派驻闲置员工收租分红**、**暂停 / 设置 / 公告三分离**。
- **🎵 独立声音调节 & 💾 自动保存与换设备备份**
  - 总音量、背景音乐、游戏音效、环境声 4 项独立可调，内置五声音阶连击音效与四城夜景环境声；
  - 提供 3 份独立存档（`存档 1 / 2 / 3`），自动保存进度，支持存档码与本地备份文件随时跨设备转移，并可一键保存专属排档纪念图。

---

## 📁 目录结构

```text
.
├── index.html                  # 响应式双形态入口页
├── styles.css                  # 电脑宽屏双侧栏与手机竖屏自适应样式
├── app.js                      # 启动器（手势/键盘桥接、存档/设置/纪念图界面）
├── audio.js                    # 动态混音与四城环境声引擎（含兼容回退）
├── storage.js                  # 3 份存档自动保存与换设备备份/恢复
├── manifest.webmanifest        # 添加到主屏幕清单
├── sw.js                       # 离线缓存服务（页面联网优先取最新）
├── core/                       # 纯前端核心游戏引擎与渲染器
│   ├── config.js               # 数值、菜系、员工、关卡、更新公告配置
│   ├── v3-data.js              # 进货、食客羁绊、装潢与分店数据
│   ├── v4-data.js              # 5 饮品、研发台、美食大考与每日挑战数据
│   ├── v4-fx.js                # 动态柔光印章、夜色流转、天气与飞币烟花
│   ├── engine.js               # 核心状态机与全手势/键鼠交互逻辑
│   ├── renderer.js             # 高精像素渲染器与纪念图生成
│   ├── pixel-sprites.js        # 精灵与兜底绘制模块
│   └── atlas-meta.js           # 211 枚精灵图集元数据
├── assets/
│   ├── icon-192.png / icon-512.png  # 应用图标
│   ├── cover.png               # 1080×1920 竖版封面图
│   ├── sprites/                # 211 枚无损像素精灵图集 + 4 座分店 360×780 夜景
│   └── audio/                  # bgm.mp3 + 11 种 44.1 kHz 音效
├── fonts/
│   ├── NotoSansSC-Definitive.ttf    # 1,911 字形全覆盖中文字体
│   └── OFL-NotoSansSC.txt      # SIL OFL 1.1 字体协议
├── cover.png                   # 仓库展示封面图
└── .github/workflows/
    └── deploy-pages.yml        # GitHub Pages 自动部署工作流
```

---

## 🛠️ 本地运行

游戏使用标准 ES Modules，请通过任意本地静态 HTTP 服务打开（不要直接双击 `file://`）：

```bash
# 方式一：Node.js
npx serve . -l 4173

# 方式二：Python
python -m http.server 4173
```

随后访问 `http://127.0.0.1:4173/`。

---

## 📄 开源许可

- 代码部分采用 [MIT License](./LICENSE)。
- 字体 `fonts/NotoSansSC-Definitive.ttf` 源自 Noto Sans SC，遵循 [SIL Open Font License 1.1](./fonts/OFL-NotoSansSC.txt)。
