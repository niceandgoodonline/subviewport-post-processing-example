Basic documentation of editor epplied settings:

In Project Settings the `Viewport Width` and `Viewport Height` are set to 720p (e.g. 1280x720)

All 3D elements, including a world, directional light, camera, and some cubes are children of a SubViewport Node.

The Subviewport Node's `Size` matches the `Viewport Width/Height` as set in the project.

There are three CanvasItems (2D nodes) with their `Anchor Preset` on `Full Rect`.

`TextureRect` has it's `Texture` set to the Subviewport (select `Viewport` as the type)

`grain` is a `ColorRect` with it's `CanvasItem` `Material` set to this shader: https://godotshaders.com/shader/light-respecting-grain-filter/

`kuwahara` is a `ColorRect` with it's `CanvasItem` `Material` set to this shader: https://godotshaders.com/shader/generalized-kuwahara/

These 2 shaders "out of the box" do not work together but there is a "jank work around" for them:
- Order them as in the editor: grain then kuwahara. Godot renders/loads nodes top-to-bottom, inside-out.
- Adjust the Color of "kuwahara", specifically the "alpha" to "mix" the 2 shaders.

This jank work around is not always available, as flipping the ordering of these 2 shaders shows. In that case, and for production/release, it is recommended to merge all your post processing of this type into a single shader.
