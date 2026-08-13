# 光线配方

生图模型在没有明确光线约束时，默认会滑向**均匀的正面光**——这是"AI 味"最主要的来源。平光让画面失去体积、失去情绪、失去可信度。

光线不是形容词，是优先级最高的控制项。

## 光线必须写清的四件事

1. **主光源是什么**（晨光 / 街灯 / 火 / 天光 / 屏幕）
2. **光从哪个方向来**（相对相机和主体的方位）
3. **相机在光的哪一侧**（决定是逆光剪影还是正面平光）
4. **曝光按什么取向**（按亮部还是按暗部，哪一部分允许丢细节）

漏掉第 3 和第 4 项，模型就会自作主张地补光，把你精心设计的逆光变成布光均匀的影棚照。

---

## 配方目录

- [逆光剪影 Contre-jour](#逆光剪影)
- [伦勃朗光](#伦勃朗光)
- [单侧硬光](#单侧硬光)
- [阴天漫射](#阴天漫射)
- [窗光](#窗光)
- [火光](#火光)
- [霓虹夜景](#霓虹夜景)
- [街灯雨夜](#街灯雨夜)
- [屏幕光](#屏幕光)
- [顶光](#顶光)
- [月光夜景](#月光夜景)

---

## 逆光剪影

最能拉开与"AI 照片"距离的一种光，也最容易被模型破坏。

```
Subject stays between camera and the brighter background.
Camera stays on the shadow side of the subject.
The face remains in deep shadow unless explicitly lit.
Only rim light, edge light, wet speculars, eye glints, and environmental bounce reveal detail.
The entire image is exposed for the backlight, not for the face —
the face is allowed to fall into crushed shadow.
The silhouette and rim contour carry the image.
No frontal key. No flat exposure. No beauty fill. No studio light.
```

**如果模型还是给你平光**，加强：
```
The face is more than three stops darker than the background.
Facial features are barely readable, identified only by the rim contour along cheek and jaw.
```

**加强了还是不行，查几何。**逆光失败最常见的根因不是模型不听话，而是**光源方位和头部朝向撞在了同一侧**——头转向哪边脸就朝向哪边，那边有光，脸必然被照亮，模型这么画是对的。

实测案例：光源写 `high behind him, camera-left`，视线写 `past the camera's left shoulder`，脸正好转进光里，两轮迭代都压不住，直到把光源挪到 camera-right 才解决。

**写完逆光，把这两句摆在一起对一遍**：光源在哪一侧？头转向哪一侧？同侧就改一个。

## 伦勃朗光

```
Single key light from camera-left at 45 degrees horizontally and 45 degrees above eye level.
A small inverted triangle of light appears on the shadow-side cheek, bounded by the nose shadow
and the cheekbone shadow. The shadow side retains detail but sits two stops below the lit side.
No fill light on the shadow side beyond faint environmental bounce.
```

**用于**：肖像、需要体积感和古典气质的画面。

## 单侧硬光

```
Single hard light source from camera-right, roughly at subject's eye level.
Shadow edges are sharp with a transition under 2 centimeters.
The camera-left half of the face falls into near-black with no fill.
Cast shadows on the wall behind are hard-edged and clearly defined.
High contrast, at least five stops between lit and shadow side.
```

**用于**：紧张、审讯、噩梦、强戏剧性。

## 阴天漫射

```
Overcast sky as the only light source, diffused from directly above.
No visible cast shadows. Shadow transitions spread over more than 5 centimeters.
Slight downward direction creates faint shadows under the brow, nose, and chin.
Low contrast, muted colors, cool color temperature around 6500K.
```

**用于**：纪实、忧郁、真实感。**这是最不容易出错的光，适合写实人像打底。**

## 窗光

```
Single window as key light, positioned camera-left, subject standing 1.5 meters from it.
Light falls off visibly across the subject — the near shoulder is bright,
the far shoulder is two stops darker.
Soft shadow edges from the diffused daylight, hard-edged window frame shadow on the floor.
The rest of the room falls into shadow, no artificial fill.
```

**用于**：室内人像、静物、安静的日常感。

## 火光

```
Firelight is the only source, positioned low, below the subject's chin level, camera-right.
Warm orange 1800K light rakes upward across the face,
lighting the underside of the brow, nose, and jaw while the forehead falls dark.
The light flickers unevenly, brighter on protruding surfaces.
Cool blue ambient from the night sky provides faint fill on the opposite side.
Warm highlights, cold shadows.
```

## 霓虹夜景

```
Two colored practical sources: magenta neon from camera-left at shoulder height,
cyan sign light from camera-right behind the subject.
The two colors meet across the face with a visible boundary along the nose ridge.
Wet surfaces reflect both colors as vertical smears.
No white light anywhere in frame. Deep black shadows between the colored pools.
```

**注意**：双色光很容易过头变成"赛博朋克贴纸"。加一句 `colors are desaturated and dirty, not neon-saturated` 会真实很多。

## 街灯雨夜

```
Sodium vapor street lamp directly above and slightly behind the subject,
casting a narrow cone of amber light.
Rain is visible as bright streaks only inside that cone, invisible elsewhere.
The top of the head, shoulders, and nose bridge catch the light;
the eye sockets fall into deep shadow.
Wet asphalt reflects the lamp as a long vertical smear stretching toward the camera.
Everything outside the light cone reads near-black.
```

## 屏幕光

```
A phone or monitor screen is the only light source, held below the subject's face at chest height.
Cold blue-white 7000K light rakes upward, lighting the underside of the chin, nose, and brow.
The forehead and the top of the head fall into darkness.
The light is soft-edged and unnaturally even, with a faint rectangular catchlight in each eye.
The surrounding room is completely dark.
```

## 顶光

```
Single source directly overhead, pointing straight down.
Deep shadows fill the eye sockets, under the nose, and under the lower lip.
The top of the head, shoulders, and cheekbones are bright;
the eyes are nearly invisible in shadow.
No fill light from below.
```

**用于**：不安、审讯、非人感。**注意**：这是很难看的光，只在需要不适感时用。

## 月光夜景

```
Moonlight as the only source, high from camera-left, cool 4000K but desaturated toward grey-blue.
Very low overall exposure — highlights on the shoulders and cheekbone sit at mid-grey, not white.
Shadows retain a faint amount of detail, never pure black.
No warm light anywhere. No artificially lifted exposure.
Grain is visible in the shadow areas, consistent with low-light capture.
```

**注意**：模型很爱把夜景提亮成傍晚。`overall exposure stays low, this reads as night not dusk` 这句要加。

---

## 通用防平光锁

任何配方后面都可以贴一句：

```
No frontal key light. No beauty fill. No studio three-point lighting.
The light has a single identifiable source and a single identifiable direction.
```

## 光线与色温的一致性

模型经常给你"暖光配暖阴影"，这是错的，真实光线里冷暖是分离的：

```
Warm highlights and cool shadows.
（火光、钨丝灯、夕阳场景用这句）

Cool highlights and warm shadows.
（阴天、月光、荧光灯场景用这句）
```

写上这一句，画面的可信度会明显提高。

**但要小心叠加。**冷暖分离锁会和光源色温、风格锚点自带的色温**相加**，不会被后面一句"去饱和"压住。

实测翻车案例：钠灯（琥珀）+ `Kodak Vision3 500T`（钨丝片，偏暖）+ `warm highlights` = 三重橙色，出图橙得发假，结尾的 `desaturated and muted` 完全无效。

**规则**：光源色温、风格锚点色温、冷暖分离锁，同一方向最多用两个。如果光源本身色彩就很强（钠灯、火光、霓虹、夕阳），风格锚点换中性的（`Kodak Portra 400` 或干脆不写），冷暖锁也可以省掉——光源已经把活干了。

去饱和要跟着颜色一起写，不要留到结尾：

```
the amber is dirty and washed out, not saturated orange
```

比结尾单写一句 `desaturated` 有效得多，因为它贴在它要约束的那个颜色旁边。
