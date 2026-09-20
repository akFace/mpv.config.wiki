# Shader / Video Filter Selection Guide

> Note: This document was translated by AI-translated and may contain some inaccuracies.

When mpv starts, video enhancement shaders and frame interpolation are **disabled by default**. They are enabled only when the user explicitly selects an option.

```text
mpv startup defaults:
      ┌──────────────┐
      │ Normal       │
      │ playback     │
      │ No Anime4K   │
      │ No frame     │
      │ interpolation│
      │ No shader    │
      │ chain        │
      └──────────────┘
               │
               │ User explicitly selects an option
               │ from the right-click context menu
               ↓
      ┌───────────────────┐
      │ Video Enhancement │
      ├───────────────────┤
      │ Anime4K HQ/Fast    │
      │ ArtCNN + RAVU      │
      │ FSRCNNX            │
      │ SSim               │
      │ RAVU               │
      │ NNEDI3             │
      │ CFL                │
      │ FSR                │
      │ Sharpen            │
      └───────────────────┘
```

> **Note:** The recommendations below were organized by ChatGPT based on the Shader / combination options currently provided in this project's `input.conf`. Actual results can vary significantly depending on the source video, encoding quality, original resolution, and display device. In practice, it is recommended to compare different options using A/B testing.

## Filter / Preset Overview

| Filter / Preset | Main Purpose | Processing Target | Key Characteristics | Best For | Image Characteristics | GPU Load | Rating |
|---|---|---|---|---|---|---|---|
| Anime4K Mode A/B/C – HQ | Anime enhancement + upscaling | Luma / image detail | Multi-stage anime optimization using CNN + Restore + Upscale | 720p / 1080p anime → 4K | Strong detail enhancement, sharp lines | 🔴 High | ⭐⭐⭐⭐⭐ |
| Anime4K Mode A/B/C – Fast | Anime enhancement + upscaling | Luma / image detail | Lightweight version of HQ with reduced model complexity | Mid-/low-end GPU + anime | Close to HQ, but slightly lower detail and stability | 🟡 Medium | ⭐⭐⭐⭐½ |
| Anime4K A+A / B+B / C+A | Anime enhancement combination | Luma | Multi-stage / multi-model combinations with stronger enhancement | Low-resolution, soft, or blurry anime | Stronger processing, but more prone to over-processing | 🔴 High | ⭐⭐⭐⭐ |
| A4K-DTDD | Anime line restoration | Luma | Darken + Thin + Denoise + Deblur | Older or low-bitrate anime | Strengthens lines while reducing noise and blur | 🟡–🔴 | ⭐⭐⭐⭐½ |
| Anime4K Restore | Detail restoration | Luma | CNN Restore; not primarily intended for upscaling | Soft-looking 1080p anime | More natural than simple sharpening | 🟡 Medium | ⭐⭐⭐⭐⭐ |
| Anime4K Upscale | Anime upscaling | Luma | CNN / GAN ×2 upscaling | Anime with insufficient resolution | Noticeable detail enhancement | 🟡–🔴 | ⭐⭐⭐⭐½ |
| ArtCNN + RAVU | General-purpose upscaling | Luma + Resize | CNN reconstruction + RAVU for final scaling | Live action / anime / games | Sharp with good naturalness | 🔴 High | ⭐⭐⭐⭐⭐ |
| ArtCNN + RAVU R2 | High-quality general upscaling | Luma + Resize | High-quality CNN + RAVU | 720p / 1080p → 4K | Rich detail, relatively natural | 🔴 High | ⭐⭐⭐⭐⭐ |
| ArtCNN + RAVU R3 | High-quality general upscaling | Luma + Resize | More quality-oriented RAVU pipeline | High-quality sources | Clear and sharp | 🔴 High | ⭐⭐⭐⭐⭐ |
| ArtCNN + RAVU LITE R4 | Lightweight general upscaling | Luma + Resize | Reduced computational load | Moderate GPU performance | Good balance between quality and performance | 🟡 Medium | ⭐⭐⭐⭐½ |
| FSRCNNX + SSimDownscaler + KrigBilateral | General-purpose upscaling | Luma + Chroma / Resize | CNN + high-quality scaling + edge-aware processing | Live action, anime, older video | Sharp with noticeable detail enhancement | 🔴 High | ⭐⭐⭐⭐½ |
| FSRCNNX | Luma upscaling | Luma | Classic CNN ×2 | 720p / 1080p → higher resolution | Sharp and relatively efficient | 🟡–🔴 | ⭐⭐⭐⭐½ |
| SSimSuperRes + SSimDownscaler | Structural reconstruction + upscaling | Luma / image structure | Reconstruction based on structural similarity | Live action, movies, general video | Natural, with less obvious AI character | 🔴 High | ⭐⭐⭐⭐½ |
| RAVU Zoom R2 | High-quality scaling | Luma / Resize | High-quality traditional scaling approach | General video | Natural with stable edges | 🟡–🔴 | ⭐⭐⭐⭐½ |
| RAVU Zoom R3 | High-quality scaling | Luma / Resize | Higher-quality scaling approach | High-quality sources | Natural with good detail preservation | 🔴 High | ⭐⭐⭐⭐½ |
| RAVU Lite R4 | Lightweight high-quality scaling | Luma / Resize | Performance-optimized version | Mid-/low-end GPU | Good performance and natural results | 🟢–🟡 | ⭐⭐⭐⭐ |
| NNEDI3 | High-quality interpolation / reconstruction | Luma | Traditional edge-directed prediction algorithm | Older video, anime, natural reconstruction | Natural, with little AI character | 🔴 High | ⭐⭐⭐⭐ |
| CFL Prediction | Chroma reconstruction | Chroma | Predicts Chroma using Luma information | 4:2:0 video, color edges | Improves chroma detail | 🟡 Medium | ⭐⭐⭐⭐⭐ |
| KrigBilateral | Chroma / edge reconstruction | Chroma / Resize | Kriging + bilateral edge-aware processing | General video | Smoother edges and good color reconstruction | 🟡–🔴 | ⭐⭐⭐⭐½ |
| FSR EASU | High-quality spatial upscaling | Resize | AMD Edge-Adaptive Spatial Upsampling | Limited GPU performance, real-time playback | Strong quality/performance balance | 🟢 Low | ⭐⭐⭐⭐ |
| Adaptive Sharpen | Final sharpening | Output | Adaptive sharpening based on local structure | Slightly soft video | Adds perceived clarity | 🟢 Low | ⭐⭐⭐⭐ |
| Anime4K Denoise / Deblur | Denoising / deblurring | Luma | Optimized for anime content | Old or heavily compressed anime | Reduces noise and restores lines | 🟡 Medium | ⭐⭐⭐⭐ |

## Anime4K GPU Tier Guide

### Higher-performance GPUs

Suitable for GPUs such as **GTX 1080, RTX 2070, RTX 3060, RX 590, Vega 56, RX 5700 XT, RX 6600 XT**, and above.

`Alt+xx` indicates the keyboard shortcut. The same options can also be selected from the right-click context menu.

```text
Alt+F1   Anime4K: Mode A (HQ)
Alt+F2   Anime4K: Mode B (HQ)
Alt+F3   Anime4K: Mode C (HQ)
Alt+F4   Anime4K: Mode A+A (HQ)
Alt+F5   Anime4K: Mode B+B (HQ)
Alt+F6   Anime4K: Mode C+A (HQ)
```

### Lower-performance GPUs

Suitable for GPUs such as **GTX 980, GTX 1060, RX 570**, and below.

```text
Alt+F7   Anime4K: Mode A (Fast)
Alt+F8   Anime4K: Mode B (Fast)
Alt+F9   Anime4K: Mode C (Fast)
Alt+F10  Anime4K: Mode A+A (Fast)
Alt+11   Anime4K: Mode B+B (Fast)
Alt+F12  Anime4K: Mode C+A (Fast)
```

> **Note:** These GPU tiers are approximate guidelines rather than strict hardware requirements. Actual performance depends on the GPU, driver, mpv configuration, output resolution, shader chain, and source video.

## Which Preset Should You Choose?

| Scenario | First Choice | Second Choice |
|---|---|---|
| 480p anime → 4K | **Anime4K HQ** | **A4K-DTDD** |
| 720p anime → 4K | **Anime4K HQ** | **ArtCNN + RAVU** |
| 1080p anime → 4K | **Anime4K** | **ArtCNN + RAVU** |
| 720p live action → 4K | **ArtCNN + RAVU** | **SSimSuperRes** |
| 1080p live action → 4K | **ArtCNN + RAVU** | **SSimSuperRes** |
| 720p old movie → 4K | **SSim / RAVU** | **FSRCNNX** |
| Old anime | **A4K-DTDD** | **Anime4K Restore** |
| High-quality Blu-ray anime | **Anime4K / RAVU** | **ArtCNN** |
| High-quality Blu-ray live action | **ArtCNN + RAVU** | **RAVU** |
| Moderate GPU performance | **RAVU Lite** | **FSR EASU** |
| Low-end GPU | **FSR EASU** | **RAVU Lite** |
| Natural-looking output | **RAVU / SSim** | **NNEDI3** |
| Maximum detail | **ArtCNN + RAVU** | **Anime4K HQ** |
| Only need to improve color edges | **CFL Prediction** | **KrigBilateral** |
| Image still looks slightly soft | **Adaptive Sharpen** | — |
| Native 4K | **Disable upscaling** | — |

## Quick Selection by Problem

| Problem | Consider First | Reason |
|---|---|---|
| 720p anime looks too blurry | **Anime4K HQ** | Designed to enhance anime lines and details, making it suitable for lower-resolution anime |
| 1080p anime → 4K | **Anime4K HQ / ArtCNN + RAVU** | The two approaches have different characteristics; compare them with A/B testing |
| Old anime has soft or blurry lines | **A4K-DTDD** | Combines Darken, Thin, Deblur, and Denoise for line restoration |
| Anime is already clear but has low resolution | **Anime4K Upscale** | Focuses on upscaling without necessarily requiring the full Restore pipeline |
| Anime has compression artifacts or blur | **Anime4K Restore** | Focuses more on detail restoration than simple upscaling |
| 720p live action → 4K | **ArtCNN + RAVU** | More general-purpose and not limited to anime |
| 1080p live action → 4K | **ArtCNN + RAVU** | Well suited to live action, movies, and other general content |
| Prefer a natural look and dislike an obvious AI look | **RAVU / SSim** | More oriented toward traditional scaling or structural reconstruction, often producing a more natural appearance |
| Very powerful GPU and high image quality is the priority | **ArtCNN + RAVU / Anime4K HQ** | Can handle more computationally intensive processing |
| Average GPU | **RAVU Lite / FSR EASU** | Good balance between image quality and performance |
| Very weak GPU | **FSR EASU** | Low computational cost and suitable for real-time playback |
| Insufficient Luma detail | **FSRCNNX / ArtCNN / NNEDI3** | Primarily targets Luma detail and upscaling |
| Blurry color edges | **CFL Prediction** | Uses Luma information to improve Chroma detail |
| Image is only slightly soft | **Adaptive Sharpen** | Suitable as a final, light sharpening step |
| Old video has significant noise | **Anime4K Denoise / KrigBilateral** | Intended for denoising and edge/chroma processing respectively |
| Native 4K source | **Usually no upscaling needed** | The source already matches the target resolution, so additional upscaling generally provides limited benefit |

## Shader Usage Notes

### 1. Do not stack every shader together

Some options in this project are already complete processing chains, for example:

```text
ArtCNN + RAVU
FSRCNNX + SSimDownscaler + KrigBilateral
SSimSuperRes + SSimDownscaler
Anime4K Mode A/B/C
```

Treat these as **complete presets** and choose one appropriate chain rather than repeatedly stacking all of their individual components.

### 2. Higher resolution does not automatically mean better quality

Native 4K video usually does not need additional upscaling. Likewise, high-bitrate, high-quality sources do not necessarily benefit from aggressive AI upscaling.

### 3. A blurrier image does not necessarily require a stronger shader

For low-bitrate, heavily compressed, or noisy video, aggressive upscaling may also enhance compression blocks, noise, and other artifacts. In these cases, a restoration, denoising, or structural-reconstruction approach may be more appropriate.

### 4. Actual results depend heavily on source quality

The same shader can behave very differently on anime, live action, and game footage. In practice, first choose a suitable approach based on the video type and GPU performance, then compare the results using A/B testing.

## Practical Rule of Thumb

- **Anime:** Start with Anime4K.
- **General-purpose live action / movies:** Start with ArtCNN + RAVU.
- **Natural-looking scaling:** Try RAVU or SSim.
- **Older or degraded anime:** Try A4K-DTDD or Anime4K Restore.
- **Limited GPU performance:** Try RAVU Lite or FSR EASU.
- **Chroma/color-edge problems:** Try CFL Prediction.
- **Slightly soft output:** Add Adaptive Sharpen as a final step.
- **Native 4K:** Usually leave upscaling disabled.

> **Final recommendation:** There is no universally optimal shader. Source quality, content type, target resolution, display characteristics, and GPU performance all affect the result. The tables above are intended as practical starting points; for the best result, compare suitable presets on the actual video you are watching.
