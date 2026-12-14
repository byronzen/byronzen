# Hi, I'm byronzen

**AI 产品经理（AI 游戏方向） · Playable-First Multimodal Game Builder**

专注于 **AI 原生游戏玩法设计、多模态 AI 生产管线（2D / 3D / 语音 / 配乐）工程化落地、可玩优先（Playable-First）验真与量化质量门禁**。  
本主页收录的每一款作品均提供 **HTTPS 免安装在线试玩链接 + 完整开源源码 + 全绿 CI/CD 质量门禁 + AI 游戏 PM 实战复盘**，欢迎直接点击体验。

---

## 核心可玩作品集（点击即玩 · 无需安装）

| #1 · 2.5D 横版水墨武侠动作 | #2 · 3D 霓虹海岸街机飞车竞速 |
| :---: | :---: |
| [![赤霄绘卷实机画面](https://raw.githubusercontent.com/byronzen/crimson-scroll/main/docs/screenshots/01_title.jpg)](https://byronzen.github.io/crimson-scroll/) | [![极速破界霓虹湾实机画面](https://raw.githubusercontent.com/byronzen/apex-rush-neon-bay/main/docs/screenshots/04_s3_fire_rings.jpg)](https://byronzen.github.io/apex-rush-neon-bay/) |
| **《赤霄绘卷 / Crimson Scroll》**（`v1.0.0`） | **《极速破界：霓虹湾 / Apex Rush: Neon Bay》**（`v3.1.0 稳定版`） |
| 👉 **[在线即玩（推荐戴耳机）](https://byronzen.github.io/crimson-scroll/)** ｜ **[源码与 PM 复盘](https://github.com/byronzen/crimson-scroll)** | 👉 **[在线即玩（桌面 & 移动端）](https://byronzen.github.io/apex-rush-neon-bay/)** ｜ **[源码与 PM 复盘](https://github.com/byronzen/apex-rush-neon-bay)** |
| [![CI](https://github.com/byronzen/crimson-scroll/actions/workflows/ci.yml/badge.svg)](https://github.com/byronzen/crimson-scroll/actions/workflows/ci.yml) [![Pages](https://github.com/byronzen/crimson-scroll/actions/workflows/deploy-pages.yml/badge.svg)](https://github.com/byronzen/crimson-scroll/actions/workflows/deploy-pages.yml) | [![CI](https://github.com/byronzen/apex-rush-neon-bay/actions/workflows/ci.yml/badge.svg)](https://github.com/byronzen/apex-rush-neon-bay/actions/workflows/ci.yml) [![Pages](https://github.com/byronzen/apex-rush-neon-bay/actions/workflows/deploy-pages.yml/badge.svg)](https://github.com/byronzen/apex-rush-neon-bay/actions/workflows/deploy-pages.yml) |

### 作品核心亮点速览

- **《赤霄绘卷 / Crimson Scroll》（2.5D 水墨武侠闯关动作）**：
  - **玩法与演出**：三幕完整主线 × 双主角贴地瞬切（青鸾长剑 ↔ 疏影玉扇），精准弹反破甲、红「危」轻功见切、4.0 秒四段宣纸断卷合璧奥义、6 角色多表情 2.5D Live 活立绘与防抽搐音节口型同步。
  - **多模态管线与 ROI**：Nano Banana 3 批产角色/场景/法线深度图（全项目图像仅 **`~$1.22`**）+ Google Lyria 3.5 三幕纯器乐高燃国风战歌（AI 实听质检淘汰重出）+ ElevenLabs v3 定制 **28 条**多材质冷武器碰撞拟音库（**`51 credits` ≈ `$0.01`**）；独立只读视觉盲审 `P0=0 / P1=0`，12/12 回归单测全绿。
- **《极速破界：霓虹湾 / Apex Rush: Neon Bay》（3D 霓虹海岸街机飞车竞速）**：
  - **玩法与奇观**：5,600 m 六段闭合 3D 赛道（三连 Q 型过山车 180° 倒悬追尾 + 侧拍烈焰穿桥 + 跨海五连火圈隧道 + 五层暴雨闪电 + 水翼陆水变形），支持赛中按 `L` 逐层检视 8-Step Look-Dev；内置阿凯×小梨 **52 条**零字幕双人实时语音解说与 14.8 s 浅水镜面三人合影颁奖。
  - **3D 管线与量化门禁**：Tripo v3.1 英雄车/车手 + Blender 5.3 纯代码 15 套精模与 4 动作 NLA 绑骨 + 5 张 KTX2 图集 + 82 条 48 kHz BS.1770 音频；**201 项**发行资产 100% 登记许可证（`24.21 MB ≤ 25 MB`、`139.67 MiB ≤ 160 MiB` KTX2 显存）；v3.1.0 稳定版专项根治车辆接触（12 场回放交叠 **`100,172 → 0`**、车轮相交 **`4/36 → 0/36`**）、五环落地镜头遮挡（`254 → 0`）与暴雨 4× CPU 限速帧率（高档 `p95: 16.7 → 8.6 ms`），39/39 60 Hz 仿真与 52/52 浏览器检查全绿。

---

## 跨品类 AI 游戏管线能力矩阵（2.5D 动作 × 3D 竞速）

| 能力维度 | 《赤霄绘卷 / Crimson Scroll》 | 《极速破界：霓虹湾 / Apex Rush: Neon Bay》 |
| :--- | :--- | :--- |
| **品类与引擎** | 2.5D 横版水墨动作 · PixiJS v8 (WebGL2) + 自定义法线重光照 | 3D 街机竞速 · Three.js r174 (WebGL2) + Bloom/SMAA/FXAA + Draco/KTX2 |
| **视觉多模态管线** | Nano Banana 3 批产 + Alpha 去边/紧包 + `_nd` 法线深度 + 嘴部 ROI | Tripo v3.1 + Blender 5.3 `bpy` 纯代码 15 套件 + 8-Step Look-Dev 契约 |
| **音频与语音体系** | Lyria 3.5 三幕高燃国风 BGM + ElevenLabs v3 28 条冷武器拟音 + 实时口型 | ElevenLabs `eleven_v4` 7 角色独立音色（52 条双人解说 + 15 条颁奖感言）+ BS.1770 母带 |
| **自动化质量门禁** | TypeScript + Vitest 12 项回归 + 35/35 音频解码验真 + 视觉盲审清零 | TypeScript + 39 项 60 Hz 仿真 + 201 项资产/显存/许可证门禁 + 52/52 GPU 实拍 |
| **代表性产品决策** | 砍除“伪弹幕”回归贴地近战破甲弹反；依据真机听感专项重构国风配乐与冷武器材质 | 砍除损毁/维修 5 秒打断保心流；独立接触模块与镜头避让实现 0 穿模、0 遮挡交付 |

---

## AI 游戏产品经理核心方法论

1. **Playable-First 倒置流水线**：先以 `$0` 资产交付白盒/灰盒可玩切片，2 分钟真机验真核心手感、镜头与关卡节奏；拍板“好玩”后再解锁多模态资产投入，从源头杜绝“先烧美术预算、最后不好玩”。
2. **多模态工业化质控与成本意识**：坚持统一资产规范、自动化体积/显存/响度/透明边缘门禁与 100% 许可证登记（清晰区分 MIT 代码、CC0、自研程序化与 AI 生成资产），不合格资产定向返工，实现极高产研 ROI。
3. **数据化验收闭环**：将“画面好不好看、手感顺不顺畅”拆解为可执行的自动化门禁——60 Hz 确定性仿真胜率、真实 GPU 帧间隔 `p95` 与 draw calls、独立只读视觉盲审 `P0=0 / P1=0`、以及真实玩家试玩反馈闭环。

---

## 双作精选视觉速览

| 《赤霄绘卷》· 宣纸断卷终结 | 《赤霄绘卷》· 双姝合璧 Live 分镜 | 《极速霓虹湾》· S2 倒悬大回环 | 《极速霓虹湾》· 浅水镜面三人颁奖 |
| :---: | :---: | :---: | :---: |
| ![赤霄绘卷宣纸断卷](https://raw.githubusercontent.com/byronzen/crimson-scroll/main/docs/screenshots/03_act1_parchment.jpg) | ![赤霄绘卷双姝合璧](https://raw.githubusercontent.com/byronzen/crimson-scroll/main/docs/screenshots/06_shuying_ult_duo.jpg) | ![极速霓虹湾倒悬回环](https://raw.githubusercontent.com/byronzen/apex-rush-neon-bay/main/docs/screenshots/02_s2_inverted_loop.jpg) | ![极速霓虹湾三人颁奖](https://raw.githubusercontent.com/byronzen/apex-rush-neon-bay/main/docs/screenshots/08_podium_harbor.jpg) |
