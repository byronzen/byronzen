# 朱俊杰（byronzen）

**AI 游戏产品经理 · AI 玩法原型策划（广州）**  
15 年行为心理学与 10 人团队交付背景，专注用多智能体工作流做 **可玩优先（Playable-First）的 2D/3D 游戏原型** 与 **运行态 AI 角色对话成本/稳定性验证**。

> **分工说明**：以下 4 款开源原型均由本人主导玩法定义、体验拆解、多模态资产编排、自动化校验与试玩改刀，底层编码与部分视听资产通过 Claude Code / Codex / Nano Banana 3 / Tripo / Blender / ElevenLabs 协同产出。全部源码与实测成本公开可查。

---

## 4 款在线可玩原型（桌面与手机浏览器免安装）

> 提示：当前在线试玩托管于 GitHub Pages（如国内网络加载偏慢可稍候刷新；国内直连镜像与 B 站实机视频同步整理中）。

| #1 主打 · 3D 卡通海港搜打撤射击（4.89 MB 秒开） | #2 运行态 AI 对话与成本治理原型 |
| :---: | :---: |
| [![金港柴兵8秒实机演示](https://raw.githubusercontent.com/byronzen/paw-extract/main/docs/screenshots/paw_extract_demo_8s.gif)](https://byronzen.github.io/paw-extract/) | [![赤霄夜话沉浸首屏](https://raw.githubusercontent.com/byronzen/crimson-inn-ai/main/docs/screenshots/01_inn_stage.jpg)](https://byronzen.github.io/crimson-inn-ai/) |
| **《金港柴兵 / Paw Extract》** | **《赤霄夜话 / Crimson Inn AI》** |
| 👉 **[在线试玩](https://byronzen.github.io/paw-extract/)** ｜ **[源码与复盘](https://github.com/byronzen/paw-extract)** | 👉 **[在线试玩](https://byronzen.github.io/crimson-inn-ai/)** ｜ **[源码与压测日志](https://github.com/byronzen/crimson-inn-ai)** |
| **#3 3D 霓虹海岸街机竞速** | **#4 2.5D 横版水墨武侠动作** |
| [![极速破界霓虹湾实机画面](https://raw.githubusercontent.com/byronzen/apex-rush-neon-bay/main/docs/screenshots/04_s3_fire_rings.jpg)](https://byronzen.github.io/apex-rush-neon-bay/) | [![赤霄绘卷实机画面](https://raw.githubusercontent.com/byronzen/crimson-scroll/main/docs/screenshots/01_title.jpg)](https://byronzen.github.io/crimson-scroll/) |
| **《极速破界：霓虹湾 / Apex Rush》** | **《赤霄绘卷 / Crimson Scroll》** |
| 👉 **[在线试玩](https://byronzen.github.io/apex-rush-neon-bay/)** ｜ **[源码与复盘](https://github.com/byronzen/apex-rush-neon-bay)** | 👉 **[在线试玩](https://byronzen.github.io/crimson-scroll/)** ｜ **[源码与复盘](https://github.com/byronzen/crimson-scroll)** |

---

## 作品要点与真实成本账本

### 1. 《金港柴兵 / Paw Extract》— 3D 卡通阳光海港搜打撤（主打）
- **核心玩法**：面向轻量 3 分钟单局节奏的「搜 · 打 · 撤 · 建」闭环（外围补给 → 中央金库 → 机械巨蟹 Boss → 8 秒撤离信号塔），支持 `V` 键俯视/越肩双 360° 视角、4 把金箱随机爆枪、1 格防挫败钛金安全箱与 3D 码头工坊。
- **关键改刀与账本**：先以灰盒验通手感，首版 56 分钟跑通（外部生成成本约 `$4.08`），随后根据亲自试玩与视觉反馈完成多轮改刀（修 144Hz 移动残影、Blender 9 骨绑定 + Three.js 实时双骨 IK 解决持枪穿帮、10% 残血防秒杀保底、圆角胶囊血甲条与立体能量弹道、HUD 降噪、Meshopt + WebP 将 12 个模型由 `12.50 MB` 压至 `2.91 MB`、整包仅 **`4.89 MB`**，累计外部成本约 `$10.66`）；配套 122 项自动化单测、23 条音频真解码与零隐私匿名反馈战报功能，现已打包发布公网平台收集陌生玩家真实留存与吐槽数据。

### 2. 《赤霄夜话 / Crimson Inn AI》— 运行态 AI 角色对话原型
- **核心验证**：承接《赤霄绘卷》战后长草期场景，探索 5 轮情绪破冰对话中「80% 本地确定性状态机 + 20% 轻量结构化 LLM」的控本架构；点击右上角「运行态面板」可查看路由、基于中文双字切分的本地轻量记忆检索，以及输入正则预过滤 + 输出 5 字段 JSON Schema 校验兜底。
- **实测账本与诚实边界**：本机实跑 `gemini-3.5-flash-lite` 17 轮全场景压测（原始 `interaction_id` 存证于仓库），对比全量调模型减少 80% Token，**单局纯 LLM API 推理费约 `¥0.0028`（仅含模型推理边际成本，未计买量 CPA、渠道分成与研发成本，不代表项目毛利率）**；实测平均延迟 `3.9s`，商用前仍需流式输出优化。公网默认走预录缓存快照防密钥泄露，支持右上角 BYOK 或本地代理直连真模型。

### 3. 《极速破界：霓虹湾 / Apex Rush: Neon Bay》— 3D 霓虹海岸街机竞速
- **核心玩法**：5.6 km 六段闭合赛道（过山车倒悬回环、跨海五连火圈、暴雨闪电与水翼变形），配 52 条双人实时中文语音解说与 14.8 秒海港颁奖。
- **关键改刀**：试玩中果断砍掉打断心流的「撞毁扣 2 分钟」改为 0.85 秒护盾，专项修复全赛道碰撞穿模并将 29 个 3D 模型压缩瘦身 73.4%（总发行资产 `24.21 MB`），配套 39 项仿真与 52 项浏览器检查。

### 4. 《赤霄绘卷 / Crimson Scroll》— 2.5D 横版水墨武侠动作
- **核心玩法**：三幕横版闯关 + 双主角贴地瞬切（青鸾长剑 ↔ 疏影玉扇），聚焦精准弹反破甲、红「危」见切慢镜与 4 秒水墨合璧分镜。
- **关键改刀与账本**：试玩中砍掉偏离手感的“伪弹幕”回归贴地近战弹反，依据实玩听感重做三幕国风配乐与 28 条冷武器碰撞拟音（整项目图像生成外部成本约 `$1.22`）。

---

## 工作方式

1. **先做可玩灰盒，再投美术和音频**：用最短时间验核心循环是否好玩，行不通果断砍掉重来，不被沉没成本绑架。
2. **明确人机边界，不轻信 AI 口头完工**：把关键规则和边界写成自动化单测、真浏览器音画解码校验和成本日志，把模糊的“感觉”落成团队可交接的标准。
3. **15 年行为心理学积淀**：习惯看真实情绪反应而非表面话术，擅长抓玩家“爽点”和“卡点”，也有 10 人一线团队管理与 PDCA 落地经验。

---

## 联系我

- **坐标**：中国 · 广州
- **方向**：AI 游戏产品经理 / AI 玩法与原型策划 / AI 创新研发产品
- **邮箱**：`745623735@qq.com`
