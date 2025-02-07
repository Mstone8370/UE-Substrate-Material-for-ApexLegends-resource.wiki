This guide helps you troubleshoot common issues that may occur in your workflow.

# Material Issues

## Pixelated Artifacts

Some Albedo textures may contain **noisy data in the alpha channel**, causing unwanted transparency. To fix this, disable `AlbedoAlphaAsOpacityMask` in the Material Instance settings.

![opacity_setting](https://github.com/user-attachments/assets/e3a2fd93-bd24-4afa-931a-b2982e84f606)

![opacity_cmp](https://github.com/user-attachments/assets/958394fe-cb9e-46c1-93c6-6e4bd1de6e87)

## Overly Dark Materials

Some materials (e.g., hair) may render darker than expected, often due to the Cavity texture map influencing both Albedo and Specular maps. Try reducing `CavityPow` in the Material Instance to lessen the Cavity map’s influence on the Albedo map.

![cavity_setting](https://github.com/user-attachments/assets/f4acb59e-6906-4a81-ae33-822c5e88f59c)

![cavity_cmp](https://github.com/user-attachments/assets/0de063a7-6caa-4fc0-886e-bc03ab0ce151)

## Translucency Sorting Issue

If multiple transparent materials overlap on a **single mesh**, the rendering order may become incorrect. Go to `Project Settings → Engine → Rendering → Translucency` and enable `Enable Order Independent Transparency (Experimental)`.

![order_setting](https://github.com/user-attachments/assets/7817a64c-db38-4739-b622-65ab77378007)

![order_cmp](https://github.com/user-attachments/assets/242d27fa-b1e2-40c3-9f65-cbe2d05a656b)

# Movie Render Queue Issue

When using Movie Render Queue, you may experience long initialization times or see frequent material recompilation. During initialization, Movie Render Queue compiles many materials, even those not directly in use.

If compile times become excessive, check for compilation errors in `[project path]/Saved/Logs`. Since this plugin uses **Substrate**, some materials may be incompatible and cause compile errors. If the log indicates errors in used materials, fix them. If the issue originated from an unused material in another plugin, **disabling that plugin** can be a quick and easy fix.

_Apple-related plugins can sometimes cause these issues. If you don’t need them, consider disabling them._