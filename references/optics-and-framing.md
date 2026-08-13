# 光学与构图语言银行

## 为什么不写 mm 和 f 值

生图模型没有"理解"镜头的物理特性，它只是见过大量图像以及图像旁边的文字。写 `85mm f/1.4` 命中的是"标注了 85mm 的照片"这个统计相关性，非常弱，而且不同模型差异极大。

写「视场角 + 相机距离 + 可观测的画面结果」命中的是画面本身的特征，跨模型稳定得多。

**一句话**：描述成片长什么样，不要描述用什么器材拍。

---

## 视场角对照表

直接把整段抄进提示词的 OPTICS 部分。

### 47° — 标准视角

```
47° diagonal field of view, standard normal lens character, camera 3 to 5 meters from subject,
natural human-eye perspective. Zero obvious distortion, natural face and body proportions,
comfortable depth of field, background readable but not exaggerated.
```
**用于**：纪实、自然的中景、不想让观众注意到镜头存在的画面。

### 84° — 经典广角

```
84° diagonal field of view, classic wide-angle lens character, camera 1 to 1.5 meters from subject.
Strong but natural perspective expansion, foreground body presence feels larger and closer,
environment remains visible to the frame edges, deep readable spatial context,
straight architectural lines stay rectilinear, no fisheye curve.
```
**用于**：人物 + 环境要同时交代、想要压迫感和临场感、狭小空间。

### 107° — 超广角矩形

```
107° diagonal field of view, wide rectilinear lens character,
camera 0.5 to 0.8 meters from foreground subject.
Immediate foreground looms large, surrounding environment spreads wide to all frame edges,
deep edge-to-edge focus, straight lines remain straight, no circular vignette, no fisheye bubble.
```
**用于**：大场景地理关系、极端沉浸感。**慎用**，容易变形失控。

### 29° — 短焦人像

```
29° diagonal field of view, short telephoto portrait lens character, camera 4 to 6 meters from subject.
Close framing achieved through lens reach, not physical proximity. Subject is razor-sharp,
background begins to compress closer behind them, face proportions are flattering and stable,
background dissolves into creamy soft bokeh, subject pops clearly from the environment.
```
**用于**：标准人像。**这是人像的默认选择**，脸型不变形。

### 18° — 长焦

```
18° diagonal field of view, classic telephoto lens character, camera 6 to 8 meters from subject.
Strong background compression, distant elements appear stacked closer behind the subject,
razor-thin focus isolates the eyes and key facial features,
foreground and background melt into soft bokeh, the image feels observed from a distance.
```
**用于**：情绪特写、想要"被观察"的疏离感。

### 8° — 超长焦观察

```
8° diagonal field of view, super-telephoto observation lens character, camera 20 to 25 meters from subject.
Extreme background compression, background flattened into a soft color wash,
only the subject is sharp, everything else dissolves into creamy bokeh.
Foreground occlusion is mandatory: blurred foreground objects occupy the lower 30 to 45 percent of frame
as oversized dark bokeh shapes, framing the subject from far away.
```
**用于**：偷拍感、狗仔视角、野生动物纪录片感、极强的距离感。注意前景遮挡是这个焦段的标志，不加就不像。

---

## 视场角选择决策

**人像类**
- 亲密特写但要看到环境 → 84°
- 标准人像 → 29°
- 情绪紧特写 → 18°
- 远距离窥视 → 8°（必须加前景遮挡）

**环境动作类**
- 自然纪实 → 47°
- 人物 + 环境并重 → 84°
- 大尺度地理关系 → 107°

**细节 / 静物**
- 标准细节 → 29° 或 18°
- 细节 + 环境同框 → 拆成两张图，别硬凑

**内容与视场角必须匹配**——广角适合环境、空间、身体贴近相机；长焦适合人像、观察、压缩、隔着距离看。把"脸部特写 + 环境地理 + 微距细节"塞进同一张图，模型会漂回中焦，三样都不到位。

---

## 可观测结果堆叠

选好视场角后，**在同一段里堆 3–4 条独立措辞的画面结果描述**。单说一遍模型经常滑走。

### 长焦效果堆叠（选 4 条以上）

```
background completely blurred into a soft warm color wash
razor focus on the subject
only the subject is sharp, everything else is soft
creamy bokeh wash behind the subject
background compressed flat behind the subject
the subject pops sharply against a dissolved background
close framing achieved through lens reach, not physical proximity
camera positioned far from the subject in physical space
atmospheric haze suspended between camera and subject
foreground occlusion frames the subject as soft dark bokeh
```

### 广角效果堆叠（选 3 条以上）

```
foreground body presence looms larger than natural
environment remains visible around the subject
deep edge-to-edge focus
straight lines stay rectilinear
wide spatial context visible to frame edges
camera physically close to subject
immersive close perspective
no telephoto compression
```

---

## 防漂移锁

如果模型反复把你的长焦画成中焦（很常见），加这句：

```
No part of this image reads as wide-angle or normal-lens coverage.
The wider view comes from the camera being farther away with the same long-lens reach,
not from a shorter lens. The background stays compressed and dissolved everywhere in frame.
```

广角反过来：

```
No part of this image reads as telephoto portrait coverage.
The environment stays visible around the subject, the camera stays physically close,
and the image keeps wide-angle spatial expansion with deep readable context.
```

---

## 构图

### 相机位置要写清四件事

- **机位高度**：齐眼 / 齐腰 / 齐地面 / 俯视 / 仰视，写具体不写"低角度"
- **机位距离**：跟视场角配套，见上表
- **机位方位**：正面 / 3/4 侧 / 正侧 / 背面
- **相机在光的哪一侧**：这条决定成败，见 `lighting-recipes.md`

### 主体在画面里的位置

不要写"构图好看"，写死位置：

```
主体占据画面左三分之一，视线朝向右侧的负空间
地平线压在画面下方 1/4 处，天空占据其余
主体头顶距画面上沿留出 8% 的空间
人物脚部被画面下沿裁切在小腿中段
```

### 打破默认对称

生图模型的默认倾向是把主体放正中、构图左右对称。不想要就明确写：

```
主体明确偏离中心，画面左右不对称，重量集中在画面右侧
```

### 常用宽高比

| 用途 | 比例 |
|---|---|
| 公众号头图 | 2.35:1 或 16:9 |
| 公众号正文插图 | 4:3 或 3:2 |
| 小红书 / 朋友圈 | 3:4 或 1:1 |
| 手机壁纸 | 9:16 |
| 电影感画面 | 2.35:1 或 21:9 |
| 海报 | 2:3 |

---

## 反模式清单

这些写法要么无效，要么有害：

- `extreme wide-angle` / `ultra wide` —— 没有量，模型自由发挥
- `wide shot` 当镜头指令用 —— 这是景别不是镜头
- `establishing shot` 当镜头指令用 —— 同上
- `zoom out` + `wide-angle` 同时出现 —— 互相矛盾
- 只用 f 值 / ISO / 镜头品牌控制 —— 见开头
- 一张图里混合"脸部特写 + 环境地理 + 微距细节" —— 必然漂移
- 一堆摄影师名字串在一起 —— 互相冲突，噪音
- 只有否定的镜头控制（"不要广角"）—— 没告诉模型要什么
