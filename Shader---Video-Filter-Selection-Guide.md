# Documentation has been moved here ⇣
- [https://mpvconfig.github.io/docs/en/shaders](https://mpvconfig.github.io/docs/en/shaders.html)
- Old documents will no longer be updated

--- 

# Shader / Video Filter Selection Guide

> Note: This document was translated by AI-translated and may contain some inaccuracies.  👉 [Source](https://github.com/akFace/mpv.config/wiki/%E8%A7%86%E9%A2%91%E6%BB%A4%E9%95%9C%E9%80%89%E6%8B%A9%E6%8C%87%E5%8D%97)

## Default mpv Behavior

When mpv starts, video enhancement filters and frame interpolation are **disabled by default**. They are only enabled when the user manually selects them.
Default mpv startup:

```
  ┌──────────────┐
  │ mpv Play     │
  │ No Anime4K   │
  │ No Frame     │
  │ Interpolation│
  │ No Shader    │
  │ Chain        │
  └──────────────┘
          │
          │ User actively selects from right-click menu
          ↓
  ┌───────────────────┐
  │ Video Enhancement │
  ├───────────────────┤
  │ Anime4K HQ/Fast   │
  │ FSRCNNX           │
  │ ArtCNN            │
  │ CuNNy             │
  │ NNEDI3            │
  │ CFL               │
  │ FSR               │
  │ Sharpen           │
  └───────────────────┘
```

> **Note:** The following recommendations are AI-organized based on the Shader presets and combinations currently provided in this project's `input.conf`.  
> Actual results can vary significantly depending on the video source, encoding quality, original resolution, and display hardware. It is recommended to compare different options during playback.

# MPV Video Enhancement Shader Combination Analysis

> Performance levels are categorized as: **Low / Medium / High / Extreme**.  
> These are estimated based on the relative GPU load when outputting 4K video on mid-range GPUs such as GTX 1660 / RTX 3050.

---

# 1. Scene Recommendation Guide

## 🎨 Anime

| Source → Output | Recommended Combination | Reason | Performance |
| :--- | :--- | :--- | :--- |
| **720p → 4K (Recommend)** | Anime4K Mode A (HQ) or Mode B (HQ) | Requires strong line reconstruction for 3x scaling; HQ provides the best results | High |
| **720p → 4K (limited performance)** | Anime4K Mode A/B/C (Fast) | Keeps the main reconstruction logic while reducing CNN complexity | Medium |
| **1080p → 4K (Recommend)** | Anime4K Mode A (HQ) or Mode B (HQ) | 2x scaling; HQ is sufficient, Fast also works | High / Medium |
| **1080p → 4K (limited performance)** | Anime4K Mode A/B/C (Fast) | Keeps the main reconstruction logic while reducing CNN complexity | Medium |
| **1080p → 4K (efficiency)** | CuNNy/2x12 or CuNNy/fast | Low overhead, suitable for daily use | Low |
| **1080p → 4K (maximum quality)** | ArtCNN/4x32 or CuNNy/8x32 | Newer AI upscaling methods with richer details | High ~ Extreme |

---

## 🎬 Live-action

| Source → Output | Recommended Combination | Reason | Performance |
| :--- | :--- | :--- | :--- |
| **720p → 4K** | FSRCNNX/2x16+SSim+Krig | High-quality upscale + post-processing correction, maintains natural textures | High |
| **720p → 4K (balanced)** | FSRCNNX/2x8+Krig | Moderate scaling with good performance efficiency | Medium |
| **720p → 4K (performance priority)** | FSRCNNX/2x2+Krig | Lightweight upscale suitable for weaker GPUs | Low |
| **1080p → 4K** | FSRCNNX/2x8+Krig or FSRCNNX/2x16+SSim+Krig | 2x scaling; 2x8 is usually sufficient, 2x16 provides sharper results | Medium / High |
| **1080p → 4K (quality focused)** | ArtCNN/32+RAVU-LITE-R4 | Preserves natural textures with moderate denoising | High |
| **1080p → 4K (efficiency)** | FSRCNNX/2x2+Krig or CuNNy/4x12 | Low overhead with natural results | Low ~ Medium |

> **Anime4K is not recommended for live-action content:**  
> Its reconstruction and denoising algorithms are optimized for animation. On real-world footage, it may create an artificial painted appearance and remove skin texture details.

## 2. Filter Combination Quick Reference

### 1. Anime4K Series

| Menu Name | Included Shaders | Function | Suitable Content | Performance |
| :--- | :--- | :--- | :--- | :--- |
| **Mode A (HQ)** | Clamp_Highlights + Restore_CNN_VL + Upscale_CNN_x2_VL + AutoDownscalePre_x2/x4 + Upscale_CNN_x2_M | Line restoration + high-quality upscaling | Anime | High |
| **Mode B (HQ)** | Same as above, Restore_CNN_Soft_VL | Soft restoration + upscaling | Anime (softer lines) | High |
| **Mode C (HQ)** | Clamp_Highlights + Upscale_Denoise_CNN_x2_VL + AutoDownscalePre_x2/x4 + Upscale_CNN_x2_M | Denoised upscaling | Anime (noisy) | High |
| **Mode A+A (HQ)** | Mode A plus an extra Restore_CNN_M layer | Secondary restoration | Anime (extreme line emphasis) | Very High |
| **Mode B+B (HQ)** | Mode B plus an extra Restore_CNN_Soft_M layer | Secondary soft restoration | Anime | Very High |
| **Mode C+A (HQ)** | Denoised upscaling + extra restoration | Denoise + restoration | Anime | Very High |
| **Mode A (Fast)** | Clamp_Highlights + Restore_CNN_M + Upscale_CNN_x2_M + AutoDownscalePre_x2/x4 + Upscale_CNN_x2_S | Lightweight line restoration + upscaling | Anime | Medium |
| **Mode B (Fast)** | Same as above, Restore_CNN_Soft_M | Lightweight soft restoration | Anime | Medium |
| **Mode C (Fast)** | Clamp_Highlights + Upscale_Denoise_CNN_x2_M + AutoDownscalePre_x2/x4 + Upscale_CNN_x2_S | Denoised upscaling + lightweight upscaling | Anime | Medium |
| **Mode A+A (Fast)** | Clamp_Highlights + Restore_CNN_M + Upscale_CNN_x2_M + Restore_CNN_S + AutoDownscalePre_x2/x4 + Upscale_CNN_x2_S | Secondary lightweight restoration | Anime | Medium |
| **Mode B+B (Fast)** | Clamp_Highlights + Restore_CNN_Soft_M + Upscale_CNN_x2_M + AutoDownscalePre_x2/x4 + Restore_CNN_Soft_S + Upscale_CNN_x2_S | Secondary lightweight soft restoration | Anime | Medium |
| **Mode C+A (Fast)** | Clamp_Highlights + Upscale_Denoise_CNN_x2_M + AutoDownscalePre_x2/x4 + Restore_CNN_S + Upscale_CNN_x2_S | Denoise + lightweight restoration | Anime | Medium |
| **A4K-DTDD** | Denoise_Bilateral_Mode + Deblur_DoG + Thin_HQ + Darken_HQ | Denoise, deblur, thin, darken | Anime (post-processing) | Medium |

> **Note**: The Anime4K series tends to produce a "smudged" or "plastic" look on live-action content and is not recommended for live-action.

---

### 2. FSRCNNX Series

| Menu Name | Included Shaders | Function | Suitable Content | Performance |
| :--- | :--- | :--- | :--- | :--- |
| **FSRCNNX/2x2+Krig** | FSRCNNX_x2_2_12_0_4_1_v1_fastv2 + KrigBilateral | Lightweight luma upscaling + chroma upscaling | Live Action / General | Low |
| **FSRCNNX/2x8+Krig** | FSRCNNX_x2_8_0_4_1 + KrigBilateral | Medium luma upscaling + chroma upscaling | Live Action / General | Medium |
| **FSRCNNX/2x16+SSim+Krig** | FSRCNNX_x2_16_0_4_1 + SSimSuperRes_RT + KrigBilateral | High-quality upscaling + post-process correction + chroma | Live Action / General | High |
| **FSRCNNX/2x56+SSim+Krig** | FSRCNNX_x2_56_16_4_1 + SSimSuperRes_RT + KrigBilateral | Ultimate-quality upscaling + post-process + chroma | Live Action (High-end) | Very High |

> FSRCNNX is a general-purpose CNN that performs naturally on live-action content and is one of the top choices for live-action sources. It includes `KrigBilateral` chroma upscaling.

---

### 3. ArtCNN Series

| Menu Name | Included Shaders | Function | Suitable Content | Performance |
| :--- | :--- | :--- | :--- | :--- |
| **ArtCNN/16** | ArtCNN_C4F16.glsl | Medium-quality luma upscaling | Anime / Live Action | Medium |
| **ArtCNN/16DS** | ArtCNN_C4F16_DS.glsl | Denoise + medium-quality luma upscaling | Anime / Live Action (noisy) | Medium |
| **ArtCNN/16DN** | ArtCNN_C4F16_DN.glsl | Strong denoise + medium-quality luma upscaling | Anime / Live Action (very noisy) | Medium |
| **ArtCNN/32** | ArtCNN_C4F32.glsl | High-quality luma upscaling | Anime / Live Action | High |
| **ArtCNN/32DS** | ArtCNN_C4F32_DS.glsl | Denoise + high-quality luma upscaling | Anime / Live Action (noisy) | High |
| **ArtCNN/32DN** | ArtCNN_C4F32_DN.glsl | Strong denoise + high-quality luma upscaling | Anime / Live Action (very noisy) | High |
| **ArtCNN/48** | ArtCNN_v0_C4F8.glsl | Very high-quality luma upscaling (larger model) | Anime / Live Action (High-end) | Very High |
| **ArtCNN/48DS** | ArtCNN_v0_C4F8_DS.glsl | Denoise + very high-quality luma upscaling | Anime / Live Action (High-end) | Very High |
| **ArtCNN/48DS_CMP** | ArtCNN_v0_C4F8_DS_CMP.glsl | Denoise + very high-quality + compression artifact repair | Anime / Live Action (High-end) | Very High |

> **Important**: The new ArtCNN menu items **no longer include `CfL_Prediction` chroma upscaling**. Users need to manually enable `CHROMA: CFL_RT` or `CHROMA: Krig` via the "Individual Shader Toggles".  
> `C4F8` is a larger model with the best quality but extremely high performance cost; `C4F16` and `C4F32` are common choices.  
> `_DS` means denoise + sharpen, `_DN` means stronger denoise, suitable for different sources.

---

### 4. CuNNy Series

| Menu Name | Included Shaders | Function | Suitable Content | Performance |
| :--- | :--- | :--- | :--- | :--- |
| **CuNNy/faster** | CuNNy-faster-DS.glsl | Extremely lightweight upscaling | Anime | Low |
| **CuNNy/fast** | CuNNy-fast-DS.glsl | Lightweight upscaling | Anime | Low |
| **CuNNy/2x12** | CuNNy-2x12-DS.glsl | Entry-level upscaling | Anime | Low |
| **CuNNy/3x12** | CuNNy-3x12-DS.glsl | Low-end upscaling | Anime | Medium |
| **CuNNy/4x12** | CuNNy-4x12-DS.glsl | Mid-low-end upscaling | Anime | Medium |
| **CuNNy/4x16** | CuNNy-4x16-DS.glsl | Balanced upscaling | Anime | Medium |
| **CuNNy/4x24** | CuNNy-4x24-DS.glsl | Mid-high-end upscaling | Anime | High |
| **CuNNy/4x32** | CuNNy-4x32-DS.glsl | High-end upscaling | Anime | High |
| **CuNNy/8x32** | CuNNy-8x32-DS.glsl | Ultimate upscaling | Anime | Very High |
| **dp4a variants** | Same as above, path `CuNNy/dp4a/`, filenames with `-Q` | Accelerated via Vulkan dp4a instructions | Anime | One tier lower than same spec |

> **Important**: The new CuNNy menu items **no longer include `CfL_Prediction` chroma upscaling**; chroma filters must be added manually.  
> CuNNy is primarily trained on visual novels and anime; its effect on live-action may be inferior to FSRCNNX / ArtCNN.  
> **The dp4a variants require `vo=gpu-next` + `gpu-api=vulkan` in `mpv.conf` and hardware support for dp4a.**

---

### 5. Individual Shader Toggles

| Menu Name | Shader | Function | Performance |
| :--- | :--- | :--- | :--- |
| LUMA: NNEDI3/x4 | nnedi3_nns128_win8x4.glsl | Edge-directed luma upscaling | Medium |
| LUMA: NNEDI3/x6 | nnedi3_nns128_win8x6.glsl | Higher-quality edge-directed luma upscaling | High |
| LUMA: FSRCNNX/2x16 | FSRCNNX_x2_16_0_4_1.glsl | Luma upscaling | High |
| LUMA: RAVU-ZOOM-R2 | ravu_zoom_r2.glsl | RAVU luma scaling | Medium |
| LUMA: RAVU-ZOOM-R3 | ravu-zoom-ar-r3.hook | RAVU luma scaling (higher quality) | Medium |
| LUMA: RAVU-LITE-R4 | ravu-lite-ar-r4.hook | RAVU lightweight luma scaling | Low |
| SSimSuperRes_RT | SSimSuperRes_RT.glsl | Post-process sharpening correction | Medium |
| SSimDownscaler_RT | SSimDownscaler_RT.glsl | Downscaling (high → low) | Medium |
| CHROMA: CFL_RT | CfL_Prediction_RT.glsl | Chroma upscaling | Low |
| CHROMA: Krig | KrigBilateral.glsl | Chroma upscaling | Low |
| AMD: FSR_EASU_RT | AMD_FSR_EASU_rgb_RT.glsl | AMD FSR upscaling (EASU) | Low |
| AMD: FSR_RGB_RT | AMD_FSR_rgb_RT.glsl | AMD FSR upscaling (RGB) | Low |
| Anime4K: Restore | Anime4K_Restore_CNN_M.glsl | Line restoration | Medium |
| Anime4K: Upscale | Anime4K_Upscale_GAN_x2_M.glsl | GAN upscaling | High |
| OUTPUT: Adaptive Sharpen_RT | adaptive_sharpen_RT.glsl | Adaptive sharpening | Low |

> These toggles can be switched individually to fine-tune or stack onto existing combinations. In particular, **CHROMA: CFL_RT** and **CHROMA: Krig** must now be enabled manually to get chroma upscaling.


# 3. Performance Usage Summary

| Level | Typical Combinations | Recommended GPUs |
| :--- | :--- | :--- |
| **Low** | CuNNy/faster, CuNNy/fast, CuNNy/2x12, FSRCNNX/2x2+Krig, CfL_Prediction, adaptive_sharpen | GTX 1050 / Integrated Graphics |
| **Medium** | Anime4K Fast series, CuNNy/3x12~4x16, FSRCNNX/2x8+Krig, ArtCNN/16+SSim | GTX 1660 / RTX 3050 |
| **High** | Anime4K HQ series, CuNNy/4x24~4x32, FSRCNNX/2x16+SSim+Krig, ArtCNN/32+RAVU | RTX 3060 / RTX 4060 |
| **Extreme** | Anime4K Mode A+A/B+B/C+A (HQ), CuNNy/8x32, FSRCNNX/2x56+SSim+Krig, ArtCNN/32+RAVU-ZOOM-R3 | RTX 4070 and above |

> **dp4a versions** (`CuNNy/dp4a/*-Q`) are usually around 20%~50% faster than standard versions with the same model size, but require Vulkan support and compatible hardware.

### Anime4K / GPU
- GPU: (Eg. GTX 1080, RTX 2070, RTX 3060, RX 590, Vega 56, 5700XT, 6600XT) Above


   Anime4K: Mode A (HQ)  
   Anime4K: Mode B (HQ)  
   Anime4K: Mode C (HQ)  
   Anime4K: Mode A+A (HQ)  
   Anime4K: Mode B+B (HQ)  
   Anime4K: Mode C+A (HQ)

- GPU: (Eg. GTX 980, GTX 1060, RX 570) below    
   Anime4K: Mode A (Fast)  
   Anime4K: Mode B (Fast)  
   Anime4K: Mode C (Fast)  
   Anime4K: Mode A+A (Fast)  
   Anime4K: Mode B+B (Fast)  
   Anime4K: Mode C+A (Fast)

---

## 4. General Recommendations

1. **Prioritize chroma upscaling**:  
   Place `CfL_Prediction` or `KrigBilateral` at the beginning of the shader chain to improve color edge quality.

2. **Use only one luma upscaler**:  
   Do not use ArtCNN + RAVU luma upscaling at the same time, as this causes redundant processing and unnecessary performance overhead.

3. **Apply post-processing after upscaling**:  
   `SSimSuperRes_RT` and `adaptive_sharpen_RT` are used to correct artifacts introduced after upscaling.

4. **Use downscaling only for high → low resolution conversion**:  
   `SSimDownscaler_RT` is suitable for playing 4K sources on 1080p displays. It is not intended for low → 4K upscaling.

5. **Anime4K Clamp_Highlights behavior**:  
   Under `vo=gpu-next`, `Clamp_Highlights` may cause the image to appear darker.  
   Adding `linear-downscaling=no` can be used as a workaround.

6. **dp4a requires Vulkan**:  
   When using the CuNNy dp4a version, set:
```

gpu-api=vulkan
gpu-context=winvk

```

7. **Real-time switching and comparison**:  
Different shader combinations can be quickly compared using shortcuts configured in `input.conf` (such as `Alt+F1~F12`).  
Press `Shift+I`, then press `2` to view frame timing information and confirm whether the shader is active.

### Shader Usage Notes

1. **Do not stack all shaders together.**

   Some presets in this project are already complete processing pipelines, for example:

```text
   ArtCNN + RAVU
   FSRCNNX + SSimDownscaler + KrigBilateral
   Anime4K Mode A/B/C
```

These should be treated as complete solutions and selected individually, rather than repeatedly stacking all components together.

2. **Higher resolution does not always mean better super-resolution.**

   Native 4K videos usually do not require additional upscaling.
   High-bitrate and high-quality sources may also not benefit from aggressive AI super-resolution processing.

3. **A blurrier image does not always require a stronger shader.**

   For low-bitrate, heavily compressed, or noisy videos, powerful upscaling may enhance compression blocks, noise, and artifacts together with details.
   In such cases, restoration, denoising, or structural reconstruction approaches may provide better results.

4. **The actual effect of different shaders depends heavily on source quality.**

   The same shader can perform very differently on anime, live-action footage, and game content.
   In practice, choose shaders based on video type and GPU performance first, then perform A/B comparisons to find the most suitable combination.




