<div align="center">

# 🏮 深夜像素排档 · Midnight Pixel Stall (v2.6)

**零平台耦合 · 零外网依赖 · 原创伪像素风深夜大排档模拟经营 H5 游戏**

[![Play Online](https://img.shields.io/badge/🎮_立即在线试玩-GitHub_Pages-ff8a30?style=for-the-badge)](https://like-study1.github.io/midnight-pixel-stall/)
[![Version](https://img.shields.io/badge/Version-v2.6-ffd659?style=for-the-badge)](#)
[![Engine](https://img.shields.io/badge/Engine-Canvas_2D_%2F_Pure_ESM-5ee39a?style=for-the-badge)](#)
[![License](https://img.shields.io/badge/License-MIT-6cd9ff?style=for-the-badge)](./LICENSE)

<p>
  <a href="https://like-study1.github.io/midnight-pixel-stall/">
    <img src="./cover.png" alt="深夜像素排档封面" width="300" />
  </a>
</p>

**[👉 点此直接开玩（支持手机竖屏 & 桌面浏览器）](https://like-study1.github.io/midnight-pixel-stall/)**

</div>

---

## ✨ 游戏特色

- **4 大菜系 · 12 道招牌夜宵**
  - **烧烤**：炭火烤串、蜜汁烤鸡翅、蒜蓉烤生蚝
  - **主食**：秘制卷饼、铁板炒饭、脆皮锅贴
  - **粉面**：深夜拉面、酸辣肥肠粉、招牌海鲜锅
  - **海鲜**：铁板鳗鱼饭、麻辣小龙虾、炭烤大龙虾
- **3 款手打饮品与精准倒饮机制**：热绿茶、冰扎啤、冰块水，卡点倒出「完美饮品」享 `1.35×` 收益加成与双倍狂热充能。
- **🔥 满堂红狂热时刻（Fever Mode）**：攒满 15 点狂热能量触发 9 秒狂热（烹饪提速 `1.4×`、小费加成），结束后进入 12 秒冷却；顾客等怒离场将清零能量，节奏爽快刺激。
- **👥 8 位个性员工协同与 4 级扩店**：从「街边小排档」一路扩建到「深夜旗舰店」，解锁最多 4 席吧台、4 口炉灶与 4 个在岗员工位；支持扩店自动上岗与一键替换上岗（林小满、赵大奔、王翠花、周铁柱、许清茶、苏糖糖、顾承豪、陈老爹）。
- **🌙 12 天特色关卡 + 无限无尽模式**：每日夜间事件轮换，外加 **30 位食客图鉴** 与 **10 项经营成就**。
- **💾 纯本地离线运行**：168 枚原创像素精灵图集 + 12 份预制 44.1 kHz MP3 音效/BGM + 1,248 字形中文字体子集，全量打包在仓库内，配合 `localStorage` 自动保存进度（支持手机端添加到主屏幕以 PWA 模式畅玩）。

---

## 🎮 玩法简介

1. **看单备餐**：点击底部饮品槽或炉灶菜品，按食客需求即时出餐。
2. **补料与擦桌**：原料不足及时点按补给站，食客用完餐后迅速擦桌收碗可拿额外小费。
3. **养店升级**：每日打烊后用金币研发新菜、升级招牌菜价、扩建摊位、招募并培训员工，冲刺更高营业额！

---

## 📁 目录结构

```text
.
├── index.html                  # 竖屏自适应入口页（含中文字体、PWA 与 Open Graph 元数据）
├── manifest.webmanifest        # PWA 应用清单（支持移动端添加到主屏幕）
├── app.js                      # 独立运行启动器（Canvas 2D、自适应留边、点按坐标换算、自动存档）
├── audio.js                    # 标准 HTML5 <audio> 离线音频池（首次点按自动解锁）
├── storage.js                  # localStorage 本地存档封装（v4 全字段）
├── core/                       # 纯 ESM 核心引擎（零平台耦合，可复用至任意小游戏平台）
│   ├── config.js               # 数值、菜系、员工、关卡、事件、图鉴与成就配置
│   ├── engine.js               # 核心状态机与经营循环
│   ├── renderer.js             # Canvas 2D 像素风场景与 UI 渲染器
│   ├── pixel-sprites.js        # 精灵绘制辅助模块
│   └── atlas-meta.js           # 精灵图集坐标元数据
├── assets/
│   ├── sprites/                # pixel-atlas.png（168 枚精灵）、tavern-bg.png、app-icon.png
│   └── audio/                  # bgm.mp3 + 11 种 44.1 kHz MP3 音效
├── fonts/
│   ├── NotoSansSC-Subset.ttf   # 1,248 字形子集中文字体
│   └── OFL-NotoSansSC.txt      # SIL OFL 1.1 字体协议
├── cover.png                   # 1080×1920 竖版封面图
└── .github/workflows/
    └── deploy-pages.yml        # GitHub Pages 自动部署工作流
```

---

## 🛠️ 本地运行

游戏采用标准 ES Modules（`<script type="module">`），请通过任意本地静态 HTTP 服务打开（不要直接双击 `file://`）：

```bash
# 方式一：Node.js
npx serve .

# 方式二：Python
python -m http.server 8080
```

随后在浏览器访问 `http://localhost:8080`（推荐手机竖屏或开发者工具竖屏比例体验）。

---

## 📄 开源许可

- 代码部分采用 [MIT License](./LICENSE)。
- 字体 `fonts/NotoSansSC-Subset.ttf` 源自 Noto Sans SC，遵循 [SIL Open Font License 1.1](./fonts/OFL-NotoSansSC.txt)。
