<div align="center">

<img src="assets/readme/hero.svg" alt="spt-hollycut — 好莱坞片场幕后探班合影 Agent Skill" width="100%" />

<p>
  <a href="https://github.com/sptang2027/spt-hollycut/stargazers"><img src="https://img.shields.io/github/stars/sptang2027/spt-hollycut?style=flat&color=002FA7" alt="GitHub Stars" /></a>
  <a href="https://hollycut.sptang.uno"><img src="https://img.shields.io/badge/Web_Showcase-hollycut.sptang.uno-FF4500?style=flat" alt="Live Showcase" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-0F172A?style=flat" alt="MIT License" /></a>
</p>

</div>

**`spt-hollycut`** 是一个模型无关的 **Agent Skill**，能将你上传的人物参考照制作成**高度写实的好莱坞电影片场幕后探班合影**——严格锁定上传人物的面部特征与原着装，结合所选影片的经典场景、戏服扮相、摄影机/灯架/轨道车等片场痕迹，以及 Kodak Vision3 500T 胶片颗粒质感。

## 🎬 成片展示（16:9 宽银幕 & 9:16 竖屏片场探班）

以下样片均由同款人像参考图生成，支持按需指定 **16:9 / 4:3 / 3:4 / 9:16** 比例、景深与同框演员：

<div align="center">

<table>
  <tr>
    <td align="center" width="690">
      <img src="assets/examples/00-western-panavision-16x9.jpg" width="640" alt="16:9 经典西部片场 Panavision 胶片机幕后合影" /><br />
      <sub><strong>16:9 宽银幕片场</strong> · 西部小镇 × Panavision 胶片机探班</sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" valign="top" width="230">
      <img src="assets/examples/01-les-miserables-9x16.jpg" width="180" alt="9:16 悲惨世界片场幕后合影" /><br />
      <sub><strong>9:16</strong> · 《悲惨世界》片场</sub>
    </td>
    <td align="center" valign="top" width="230">
      <img src="assets/examples/02-better-call-saul-9x16.jpg" width="180" alt="9:16 风骚律师沙漠公路片场合影" /><br />
      <sub><strong>9:16</strong> · 《风骚律师》外景</sub>
    </td>
    <td align="center" valign="top" width="230">
      <img src="assets/examples/03-captain-america-9x16.jpg" width="180" alt="9:16 复仇者联盟美国队长树林片场合影" /><br />
      <sub><strong>9:16</strong> · 《复联3》树林片场</sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" valign="top" width="230">
      <img src="assets/examples/04-ironman-strange-9x16.jpg" width="180" alt="9:16 钢铁侠与奇异博士绿幕片场合影" /><br />
      <sub><strong>9:16</strong> · 漫威绿幕片场</sub>
    </td>
    <td align="center" valign="top" width="230">
      <img src="assets/examples/05-dark-knight-9x16.jpg" width="180" alt="9:16 蝙蝠侠黑暗骑士雪景片场合影" /><br />
      <sub><strong>9:16</strong> · 《黑暗骑士》雪街</sub>
    </td>
    <td align="center" valign="top" width="230">
      <img src="assets/examples/06-french-cinema-9x16.jpg" width="180" alt="9:16 法式胶片秋林片场合影" /><br />
      <sub><strong>9:16</strong> · 法式秋林片场</sub>
    </td>
  </tr>
</table>

</div>

## ✨ 核心特色

- **模型无关，零 API Key 依赖**：直接调用当前 Agent 自带的参考图生图能力（支持 Antigravity、Claude Code、Codex、Cursor 等），也可只输出整理好的完整创作指令。
- **渐进式自然对话**：不必背诵固定命令，直接发图说「用 hollycut 帮我制作这张图片」，Agent 会逐轮只补问缺失的电影、张数、画幅和合影角色。
- **原脸原衣强锁 + 质检回查**：参考人物保留原本面貌与穿着，主演还原该片时期的戏服与神态；出图后自动对照检查串脸、换衣、手部与片场细节。

## 🚀 快速安装

### 方式一：通过 `skills` CLI 一键安装（推荐）

```bash
npx skills add sptang2027/spt-hollycut
```

### 方式二：直接发给你的本地 Agent 安装

把下面这句话复制发给 Antigravity / Claude Code / Codex / Cursor：

```text
请帮我安装 GitHub 仓库 https://github.com/sptang2027/spt-hollycut 这个 Skill（可运行 npx skills add sptang2027/spt-hollycut 或克隆到技能目录），安装完成后帮我用它制作一张电影片场幕后合影。
```

### 方式三：手动克隆

```bash
# Antigravity / 通用 Agents
git clone https://github.com/sptang2027/spt-hollycut.git ~/.agents/skills/hollycut

# Claude Code
git clone https://github.com/sptang2027/spt-hollycut.git ~/.claude/skills/hollycut

# Codex
git clone https://github.com/sptang2027/spt-hollycut.git ~/.codex/skills/hollycut
```

## 🎬 使用示例

上传一张人物照片，然后自然对话即可：

```text
用 hollycut 帮我制作这张图片，电影《爱乐之城》，和男女主角在片场合影，9:16 竖幅，1 张
```

也可以交给 Agent 自动决策默认参数（1 张、9:16、浅景深、保留原着装）：

```text
用 hollycut 帮我做一张《蜘蛛侠：英雄无归》片场探班合影，参数你来定
```

## 📦 仓库结构

```text
spt-hollycut/
├── LICENSE                      # MIT 开源协议
├── README.md                    # 项目说明
├── SKILL.md                     # Skill 核心工作流与质量核对规则
├── agents/
│   └── openai.yaml              # OpenAI / Codex 技能展示元数据
└── assets/
    ├── examples/                # 16:9 与 9:16 实拍风成片展示样片
    ├── film-set-prompt.txt      # 完整电影片场探班合影提示词模板
    └── readme/hero.svg          # 仓库头图
```

<details>
<summary>🕰️ 项目演进记录：从独立全栈 Web 应用到开源 Agent Skill</summary>

- **第一阶段（早期 Web 应用）**：最初开发为独立在线产品 **Hollywood Cut（[hollycut.sptang.uno](https://hollycut.sptang.uno)）**，围绕好莱坞片场幕后抓拍场景定制了复古视觉界面与完整生成链路（早期曾配套后端与生图代理）。
- **第二阶段（轻量展示站 + 自带 Key 试玩）**：项目进入归档展示阶段后，关闭后端数据库，线上网页转为**轻量无存储体验站**——无需注册即可直接体验完整 UI 与拖拽上传，访客可通过自带 Gemini / OpenAI / KIE API Key 在浏览器试玩（不带云端影库存储，即用即走）。
- **第三阶段（演进为开源 Agent Skill）**：随着 Agent Skill 生态成熟，将核心创作工作流、参数收集逻辑与胶片级片场提示词完整抽离为本仓库 **`spt-hollycut`**，免配密钥即可在本地任意 Agent 中复用。

</details>

## 📄 开源协议

本项目基于 [MIT License](LICENSE) 开源。
