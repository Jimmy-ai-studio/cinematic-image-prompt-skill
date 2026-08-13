# 失败模式诊断表

**提示词不是描述期望，是封堵失败。**

写提示词之前先过一遍这张表，找出这张图真实存在的风险，只对这些风险下锁。全部锁一遍会稀释信号，反而让重要约束失效。

每一项给出：风险 → 现象 → 锁法。

---

## 一、构图与焦点

### 焦点散掉
**现象**：画面里三四个元素抢注意力，第一眼不知道该看哪
**锁法**：明确指定唯一的锐利元素和唯一的最亮区域
```
The subject is the only sharp element in frame; everything else is softened.
The brightest area in frame is the subject's lit shoulder; no other highlight competes.
```

### 主体被环境吞掉
**现象**：要拍人，出来的是风景，人只有几个像素
**锁法**：写死主体占画幅比例
```
The subject occupies 40% of the frame height, clearly the dominant element.
```

### 默认居中对称
**现象**：不管你怎么写，主体都在正中间，左右对称
**锁法**：
```
The subject is clearly off-center, positioned in the left third.
The composition is deliberately asymmetric, visual weight concentrated on the right.
```

### 地平线永远在正中
**锁法**：`The horizon sits in the lower quarter of the frame.`

---

## 二、人物

### 默认年轻漂亮
**现象**：你写"一个女人"，出来一个二十多岁、皮肤完美、身材标准的模特；写"一个工人"，出来一个模特扮的工人

**机理**：模型对任何未指定的人物都会滑向训练数据里最多的那类形象。**不锁年龄，就等于默认年轻。**

**锁法**：年龄必须给，而且给具体数字段，别用"中年""年长"这类词——它们和"漂亮"不冲突，模型会给你一个"漂亮的中年人"。
```
一个四十多岁的女人，眼角有细纹，皮肤松弛，不是模特
一个六十岁上下的男人，头发花白稀疏，背略驼
```
配合"皮肤可见毛孔和不均匀肤色""没有人拥有完美的皮肤"一起用。

**实测**：厨房那组锁了"四十多岁"才拿到中年形象；不锁的基准版给的是年轻女性 + 完美笑容。

### 默认微笑看镜头
**现象**：你写"忧郁的男人"，出来一个微笑看镜头的男人
**锁法**：把情绪写成肌肉动作（见 `weak-word-swaps.md` 情绪一节），并明确视线去向
```
The gaze goes past the camera's right shoulder, out of frame. Not looking at the lens.
The mouth is closed and relaxed, corners neutral, no smile.
```

### 手畸形 / 多指
**现象**：六根手指、手指融合、关节反折

**先判断值不值得锁。**现在的主流模型在**简单单手姿势**上已经相当稳（放着、扶着、握杯子），实测基本不崩。无差别给手上锁是在浪费信号预算。

真正还会翻车的是这几种：
- 多人同框，多双手都在画面里
- 手指精细动作（弹琴、编织、打手语、比复杂手势）
- 握持结构复杂的物体（乐器、工具、多个物件）
- 双手交互（交叠、握手、传递东西）

**这些情况才下锁**，给手一个明确的任务和接触点——有事做的手比空着的手正确率高得多：
```
The right hand grips the pipe with all four fingers wrapped around it,
thumb locked over the index finger; five fingers, anatomically correct.
```
如果手不重要，**直接让它出画**：`hands are out of frame` / `hands in pockets`。这依然是最省事的解法。

### 人数不对 / 重复的人
**现象**：要两个人出来三个，或者几张脸长得像同一个人

**关键**：`clearly different individuals` 这种抽象说法模型不执行，必须落到**具体的差异维度**上。

实测对照——
❌ `The two faces are clearly different individuals.` → 出来两个长相接近的同龄同族男性
✅ `All four faces are clearly different individuals of different ages and builds.` → 四张脸差异明显

**锁法**：
```
Exactly two people in frame. No additional figures anywhere, including the background.
The two are clearly different individuals: different ages, different builds,
different hair color and length, different facial hair.
```
维度给得越具体，执行越可靠。至少给两个维度，人多时给三个以上。

### 身体比例失真
**现象**：手臂过长、头身比奇怪、脖子过细
**锁法**：`Anatomically plausible adult proportions, head is one-seventh of total body height.`

### 眼神空洞 / 死鱼眼
**锁法**：`Visible catchlight in both eyes from the key light. The pupils are focused, not glazed.`

### 皮肤像蜡 / 塑料
**锁法**：
```
Skin shows visible pores, fine vellus hair, and uneven tone.
Highlights on the skin are scattered and broken, not a single smooth sheen.
```

---

## 三、光线

### 变成平光
**现象**：光从四面八方来，画面没有体积
**锁法**：见 `lighting-recipes.md` 的通用防平光锁

### 夜景被提亮成傍晚
**锁法**：`Overall exposure stays low. This reads as night, not dusk. Deep blacks are preserved.`

### 逆光被补光破坏
**锁法**：`The face falls more than three stops below the background. No fill light of any kind.`

### 冷暖不分离
**现象**：暖光配暖阴影，画面发闷
**锁法**：`Warm highlights and cool shadows.`（或反过来）

---

## 四、材质与物理

### 悬浮 / 没有重量
**现象**：脚不着地、物体飘着、没有投影
**锁法**：写接触和形变
```
The boots press into the mud, displacing it slightly at the edges.
A contact shadow anchors the feet to the ground.
```

### 材质失真
**现象**：金属像塑料、布料像纸、水像果冻
**锁法**：写材质的**微观特征**而不是名称（见 `weak-word-swaps.md` 质感一节）

### 液体不遵守重力
**锁法**：`Blood clings, drips, and pools following gravity; droplets travel in parabolic arcs.`

### 布料 / 头发不跟随运动
**锁法**：`The coat hem and hair lag behind the direction of movement.`

---

## 五、AI 味

这是最常见也最难描述的失败。它由几个具体特征组成，逐个击破：

| 特征 | 锁法 |
|---|---|
| 过度光滑 | `Surfaces retain texture and imperfection; nothing is airbrushed.` |
| 过饱和 | `Colors are desaturated and muted, closer to documentary than advertising.` |
| 假 HDR | `No HDR halos. Shadows are allowed to go black, highlights are allowed to clip.` |
| 全画面锐利 | `Only the focal plane is sharp; the rest falls off naturally.` |
| 完美对称 | `Deliberately imperfect and asymmetric.` |
| 糖水色调 | `Kodak Vision3 500T stock character, real film grain, muted contrast.` |
| 一切都太新 | `Everything shows wear: scuffs, dust, fading, uneven aging.` |

**打包版**（怀疑有 AI 味时整段贴上）：
```
Photographic realism with imperfection: visible grain, muted desaturated colors,
surfaces retain texture and wear, no airbrushing, no HDR halos, no oversaturation.
Shadows are allowed to crush to black. Nothing looks brand new or digitally perfect.
```

---

## 六、画面污染

### 冒出没要求的文字
**现象**：招牌上、衣服上出现乱码文字
**锁法**：`No text, no letters, no signage, no watermarks anywhere in frame.`
如果需要文字，单独写死内容并接受它大概率还是会错——**大多数模型的文字能力都不可靠，重要文字建议后期加**。

### 出现没提到的元素
**原因**：提示词里写了画面外的信息（"他刚从医院出来"），模型试图把它画出来
**锁法**：删掉那句话。**提示词是一份密封的当前画面文档**，画面里看不见的一律不写。

### 参考图被文字覆盖
**现象**：垫了图但出来的人不像
**原因**：用大段文字重新描述了参考图里已有的脸和身材
**锁法**：删掉那些描述，只补充新增状态
```
Face, body, proportions, and costume match the reference exactly.
Only the following is new for this image: soaked wet, right sleeve torn.
```

---

## 快速诊断流程

拿到一个需求，30 秒过一遍：

1. 有**复杂手部动作**吗（多双手 / 精细动作 / 握复杂物体 / 双手交互）？→ 给手任务，或让它出画。简单单手姿势不用管
2. 有**人**吗？→ 锁年龄（具体数字段，防默认年轻漂亮）+ 锁情绪（肌肉动作）+ 锁视线去向 + 明确"不笑、不看镜头"
3. 有**多个人**吗？→ 锁人数 + 锁面孔相异（**必须给具体维度**：年龄、体型、发色、胡须）
4. 是**夜景 / 逆光**吗？→ 锁曝光取向 + 禁补光
5. 有**接触地面 / 拿东西**吗？→ 锁接触点和形变
6. 要**写实**吗？→ 贴 AI 味打包锁
7. 画面里**该有文字吗**？→ 不该有就明确禁止

七问过完，绝大多数常见失败已经封住了。
