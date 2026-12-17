# Unity URP 2D Perspective Lighting Fix

In Unity's Universal Render Pipeline (URP) 17.x, the 2D Renderer can draw lights and shadows in the wrong place when a perspective camera views a scene at an angle. The same interpolation bug can make straight edges in a normal map appear bent.

This repository contains modified versions of URP's 2D light shader ([Light2D.shader](Fixed/Assets/Shaders/2D/Light2D.shader)) and default lit sprite shader ([Sprite-Lit-Default.shader](Fixed/Assets/Shaders/2D/Sprite-Lit-Default.shader)).

Tested with **Unity 6000.7.0f1** and **URP 17.7.0**.

## Examples

The scenes in `Assets/Scenes` use Unity's original shaders in [Reproduction](Reproduction) and the corrected shaders in [Fixed](Fixed).

### Lighting and shadows

In `LightingAndShadows`, the point light sits to the left of the orange square. In the original render, the brightest spot appears above the square and a gap separates it from its shadow.

| Original | Corrected |
| --- | --- |
| ![Bright spot above the square and a detached shadow to its right](docs/images/LightingAndShadowsStock.png) | ![Bright spot to the left of the square and a shadow starting at its edge](docs/images/LightingAndShadowsFixed.png) |

### Normal mapping

In `NormalMapping`, the orange line marks a vertical split in the normal map. Only the left half should be lit. With Unity's original shaders, the light spills across the line at the top and bottom in both **Fast** and **Accurate** modes.

| Original | Corrected |
| --- | --- |
| ![The lit edge bends into a V across the orange line](docs/images/NormalMappingStock.png) | ![The lit edge follows the orange line from top to bottom](docs/images/NormalMappingFixed.png) |

## Installation

Copy the [2D shader folder](Fixed/Assets/Shaders/2D) into your project's `Assets/Shaders` directory.

### Set the project's light shader

1. Select **UniversalRenderPipelineGlobalSettings** in the Project window.
2. From the Inspector window's **More menu (⋮)**, select **Debug**.
3. Expand **Settings → Settings List → List** and find the entry containing **Light Shader**.
4. Click the circle next to **Light Shader** to open the object picker.
5. Search for `Light2D` and select `Assets/Shaders/2D/Light2D.shader`.

### Update the sprite materials

1. From the Inspector window's **More menu (⋮)**, select **Normal**.
2. Select the materials that use `Sprite-Lit-Default`.
3. Open the **Shader** dropdown and choose **Universal Render Pipeline → 2D → Sprite-Lit-NoPerspective**.

If a sprite uses Unity's built-in material, create a material with `Sprite-Lit-NoPerspective` and assign it to the **Sprite Renderer**.

## How the fix works

Unity's `Light2D` shader samples shadows and normal maps as it draws each light. The `Sprite-Lit-Default` shader then samples the resulting light texture to shade the sprite. Both shaders use screen coordinates for these lookups.

URP's vertex shaders divide by clip-space W to get screen coordinates. The GPU normally applies perspective correction when it interpolates values between vertices. For coordinates already in screen space, that extra correction makes the shader sample the wrong pixel whenever depth varies across a triangle.

The fix adds `noperspective` to four fields so the GPU interpolates them linearly in screen space.

- [Core2D.hlsl](../../commit/2f44962f85801c07a49ea4101a4ca336a6262656#diff-2dd63656185bf79ddb8f33b8a3d3e12458e46fff0d99a64b76fd5293872b4a7f) changes `lightingUV`, which the sprite uses to sample the light texture. The sprite's own texture coordinates retain perspective correction.
- [LightingUtility.hlsl](../../commit/2f44962f85801c07a49ea4101a4ca336a6262656#diff-adf219722a72f1d41662dd1418ee547941afbc3a0a269d63cb9071e31d6b77cb) changes `shadowUV` for shadows and both declarations of `screenUV` for Fast and Accurate normal mapping.

## License

The modified shaders use the same [Unity Companion License](LICENSE.md) as the original shaders in URP 17.7.0.
