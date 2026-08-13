# 电影级生图提示词导演 · cinematic-image-prompt

一个 Claude Skill。装上之后，你说一句大白话，它还给你一条能一次出片的工业级生图提示词。

```
你：我要一张雨夜里男人站在烧毁汽车旁的图

它：（一条 300 词、锁死了空间/光学/光线/材质/失败模式的提示词，
     附中文对照、锁了什么、宽高比建议）
```

适用于 Midjourney、即梦、可灵、Nano Banana、Flux、Stable Diffusion 等主流生图工具。

---

## 它解决什么问题

生图模型不会"理解"你的意图。在你没有明确约束的每一个维度上，它都会滑向训练数据的平均值——平光、居中构图、微笑看镜头、塑料质感、悬浮的脚、六根手指。

所以出图不像，通常不是因为你的描述不够漂亮，而是因为**你没有在模型会滑走的地方钉钉子**。

这个 skill 的核心方法就一句话：

> **提示词不是描述期望，是封堵失败。**

它会先在心里过一遍这张图会怎么失败，再针对性地下锁，最后才动笔。

---

## 安装

### WorkBuddy

把整个 `cinematic-image-prompt` 文件夹放进 WorkBuddy 的 skills 目录，重启即可。

### Claude Code

```bash
git clone https://github.com/Jimmy-ai-studio/cinematic-image-prompt-skill.git ~/.claude/skills/cinematic-image-prompt
```

### Claude 桌面版 / 网页版

把仓库打包成 `.skill` 文件后上传，或直接在设置里添加 skill 目录。

### 装不了 skill 也能用

直接复制 [`SKILL.md`](SKILL.md) 的全部内容，粘贴进任意大模型的对话框（豆包 / Kimi / 元宝 / DeepSeek / ChatGPT 都行），然后正常提需求。

效果比装 skill 略弱一点（`references/` 里的深度内容不会自动加载），但核心的六条规则和工作流都在主文件里，能独立工作。需要更深的时候，把对应的 reference 文件也一并贴进去。

---

## 结构

```
cinematic-image-prompt/
├── SKILL.md                        # 主文件：工作流 + 六条核心规则 + 输出格式
└── references/                     # 按需加载，不占常驻上下文
    ├── weak-word-swaps.md          # 弱词替换表：模糊词 → 可测量表达
    ├── optics-and-framing.md       # 视场角对照、构图、可观测结果堆叠
    ├── lighting-recipes.md         # 11 种光线配方
    ├── failure-modes.md            # 失败模式诊断表 + 七步快速诊断
    └── examples.md                 # 10 组完整 Before/After 对照
```

主文件保持精干（模型每次都读），大块内容放在 `references/`，用到时才加载。**主文件单独就能干完核心工作**，reference 只做增强。

---

## 六条核心规则

装不装 skill，这六条都值得知道：

1. **空间用可测量的物理关系，不用方位形容词**
   `站在树旁边` → `靴子踩在树根圈内，右手扶在树干上`

2. **描述可观测的画面结果，不写器材参数**
   `85mm f/1.4` → `29° 对角视场角，相机距人物 4–6 米，只有人物锐利，背景压平化为糊影`

3. **光线是优先级锁，不是形容词**
   必须写清：光源是什么、从哪来、相机在光的哪一侧、曝光按什么取向

4. **关键约束用 3–4 种不同说法堆叠**
   单说一遍模型经常滑走，换措辞重复能明显提高命中率

5. **密度分配：该密的地方密**
   身份/空间/光线/手部/材质写密，泛泛美感写疏。堆形容词只会稀释信号

6. **先写期望状态，否定锁贴身放**
   不要在结尾堆一大块负面清单——它离要保护的规则太远，权重会被冲散

---

## 出处与致谢

本项目的方法论改编自 [OSideMedia/higgsfield-ai-prompt-skill](https://github.com/OSideMedia/higgsfield-ai-prompt-skill) 中的 **CINEDANCE V4** 提示词系统（MIT 协议）。感谢原作者 O-Side Media。

那套系统面向 **AI 视频**（Seedance 2.0 / Higgsfield），整理自 Higgsfield 开源的 95 分钟 AI 电影《Hell Grind》的制作实践——该片 15 人、14 天、约 50 万美元成本（其中约 40 万是 GPU 算力），前 25 分钟用了 16,181 次生成筛出 253 个成片镜头，平均每条提示词约 3,000 词。

**本项目做了这些改编：**

- **视频 → 生图**：移除时间码、多镜头剪辑、对白、音频规则；强化构图、材质、生图特有的失败模式（手部、文字、重复人物、AI 味）
- **英文 → 中文**：全部说明和示例中文化。输出的提示词默认中文（即梦、可灵、Nano Banana 对中文响应已经很好，而且你能直接改），只在用 Midjourney / SD / Flux 时输出英文
- **重构为渐进式加载**：原文档 1,331 行是单一文件，这里拆成精干主文件 + 按需加载的 references
- **新增**：11 种光线配方、七步快速诊断流程、10 组生图 Before/After 对照

需要说明的是：CINEDANCE 是社区整理的系统，**并非 Higgsfield 官方发布的《Hell Grind》原始提示词**。本项目是它的衍生作品，同样不代表 Higgsfield 官方。

---

## 相关

- [think-deeper-skill](https://github.com/Jimmy-ai-studio/think-deeper-skill) —— 同系列，把提示词从"描述期望"升级成"封堵失败"的追问式优化 skill
- [dongye-detective-skill](https://github.com/Jimmy-ai-studio/dongye-detective-skill) —— 东野圭吾风格悬疑改写，不加尸体，只重排信息

## 协议

MIT。见 [LICENSE](LICENSE)，其中保留了原作者的版权声明。
