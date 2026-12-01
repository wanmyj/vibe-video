# 9:16 角色四宫格三视图原版 Prompt

> 摘录自 Ksr桑 视频 `35:15` 实操演示画面。用于将单张角色定妆照（中性灰底棚拍）转为可供视频模型稳定锁脸、锁穿搭的 **`9:16` 2x2 四宫格参考图**。

## 使用说明
1. 上传你的角色定妆图作为参考图，生成比例选择 **`9:16`**。
2. 将下方 Prompt 中的 **`【BG】`** 替换为纯色背景（如 `neutral mid-grey`），将 **`【LIGHT】`** 替换为灯光色温（如 `neutral 5600K daylight`）。
3. `PANEL 3 (BODY FRONT)` 中刻意要求全身正面的人脸保持低细节/留白，避免小比例人脸干扰视频模型；视频模型会自动以 `PANEL 1` 和 `PANEL 2` 的大头特写为准锁定五官。

---

## 原版 Prompt（直接复制）

```text
IMAGE TASK: Convert the uploaded character reference image(s) into a 4-panel character sheet.

CRITICAL PRESERVATION OVERRIDE:
The uploaded image(s) are the ONLY design source. Preserve EXACTLY: facial structure, eyes, nose, mouth shape, hairline and hairstyle, age, skin tone and skin texture (real pores, natural stubble), body proportion and weight, every garment detail (cut, fabric, seams, wear, hardware), footwear. NO beautification, NO redesign, NO style drift, NO "improving" the face. The same person, four times — one identity across all panels.

OUTPUT FORMAT: single image, 2x2 grid, four equal panels, thin gutters, small panel labels in corners: "FACE FRONT / FACE SIDE / BODY FRONT / BACK".

PANEL 1 — TOP LEFT, FACE FRONT: head-and-shoulders close-up, face directly toward camera, calm neutral expression, eyes engaged but relaxed.
PANEL 2 — TOP RIGHT, FACE SIDE: same head-and-shoulders scale, clean profile view, same expression, same hair behavior.
PANEL 3 — BOTTOM LEFT, BODY FRONT: full-body standing pose, front view, face left intentionally featureless and low-detail (reserved for later editing), weight natural, arms relaxed at sides.
PANEL 4 — BOTTOM RIGHT, BACK: full-body standing pose, rear view — hair from behind, garment back seams, heel height, same standing spot as PANEL 3.

STUDIO SETUP (all four panels identical): seamless 【BG】 studio background, single hard key light at 45° camera-left, 【LIGHT】 tone, NO fill light, NO set dressing, NO props. Only natural contact shadows on the floor.

QUALITY: photographic character sheet for film production, even exposure, accurate fabric weave, matte skin, real pores, no gloss. Clean, clinical, production-use.

AVOID:
- FACE/BODY: no beauty filter, no skin smoothing, no makeup, no plastic skin
- LIGHT: no ambient color spill, no rim-light drama, no color temperature jump between panels
- FORMAT: no text blocks beyond small panel labels, no watermark, no second person
```
