# Store art and launcher icons

## Play Console graphics
| Asset | Size | Format | Notes |
|---|---|---|---|
| App icon | 512×512 | 32-bit PNG (with alpha), ≤ 1 MB | Upload a full square. Play applies its own rounded mask and shadow, so don't pre-round it. Keep the key art ~10% in from the edges. No text or badges ("free", "#1", "sale"). |
| Feature graphic | 1024×500 | PNG or JPEG (no alpha), ≤ 15 MB | Play may crop the edges and put a play button over the centre (if there's a promo video). Keep the title away from the edges and leave the centre free of key art. |

## Android launcher icon (adaptive, API 26+)
- Two layers, each 108×108 dp: a full-bleed **background** and a transparent **foreground**.
- The launcher shows the middle 72×72 dp and may mask it to any shape (circle, squircle, teardrop). Only a **circle 66 dp across (61% of the layer)** is guaranteed visible, so keep everything important, including decorations, inside it.
- Before shipping, preview the foreground over the background under circle, squircle and rounded-square masks, and look at it at 48 px.
- Android 13+ themed icons need an optional third, **monochrome** layer.

## Engine notes
- **Unity 6.6:** `AndroidPlatformIconKind.Round` and `.Legacy` are obsolete-as-error (CS0619). Only `.Adaptive` remains, which is fine for minSdk 26+.
  - Set it with `PlayerSettings.GetPlatformIcons(NamedBuildTarget.Android, AndroidPlatformIconKind.Adaptive)`, then call `SetTextures(background, foreground)` on each `PlatformIcon` (6 sizes, up to 432 px), then `SetPlatformIcons`.
  - Import the textures uncompressed, with no mipmaps.
  - Do this in a build script so every build gets the icon.
- **Unity:** `EditorUserBuildSettings.buildAppBundle` must be `true` for Play uploads. New apps must ship an `.aab`, not an `.apk`.
- **Check the result:** `aapt2 dump badging app.apk | grep application-icon` should list the icon at every density. Then search the launcher's app list for the app name on a device.
