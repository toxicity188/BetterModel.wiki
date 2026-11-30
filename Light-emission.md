![](https://github.com/user-attachments/assets/44328705-d9e9-4ed1-be00-c11075c23610)
![](https://github.com/user-attachments/assets/42e8a9fd-d268-4404-a88a-a70dba69cef1)

---

Light emission keeps selected model faces bright in dark areas. BetterModel uses Minecraft Java Edition’s `light_emission` model property to give those faces a minimum light level of `15`. The effect changes how the model renders and leaves the surrounding world’s light level unchanged. [Minecraft Wiki](https://minecraft.wiki/w/Model)

BetterModel **3.7.0** added automatic light emission based on texture names and render modes. [Changelog](https://github.com/toxicity188/BetterModel/blob/110d9b78ec9d774b3cf8711164cb9fb77bdc78d4/changelog/3.7.0.md)

## 🎨 Make selected faces emit light

Use either of these methods in Blockbench:

- **Use the `_e` suffix.** Following the ModelEngine naming convention, name the texture with `_e` immediately before the extension, such as `rune_e.png`. Any face that uses this texture emits light.
- **Set the texture’s render mode.** Choose **Emissive** (`emissive`) or **Additive** (`additive`) for the texture. Either mode enables light emission on every face that uses that texture.

## 🧱 Make a whole cube or group emit light

Add the `glow_` prefix to the cube or group name in the Outliner. For example, name a cube `glow_crystal` or a group `glow_lantern`.

- A tagged **cube** emits light on all its rendered faces.
- A tagged **group** makes all rendered faces of the cubes in that group emit light.

Use a texture rule when only selected faces should emit light. Use `glow_` when every rendered face should emit light regardless of its texture.

## 🔦 Example: A lantern with a glowing panel

Create a cube named `lantern` and assign different textures to its faces:

- **Front:** Assign `panel_e.png`. The front emits light because the texture name ends in `_e`.
- **Top:** Assign `indicator.png` and set its render mode to **Emissive** or **Additive**. The top emits light because of the render mode.
- **Other faces:** Assign `frame.png` with the default render mode. These faces retain their normal lighting.

BetterModel evaluates each face using the texture assigned to that face. The front and top can stay bright in a dark room while the frame darkens, even though all six faces belong to the same cube. Renaming the cube to `glow_lantern` makes the frame faces emit light too.

## 🛠️ Troubleshooting

- **A face stays dark.** Check which texture that face uses. Confirm that `_e` appears immediately before the file extension or that the texture’s render mode is **Emissive** or **Additive**.
- **The whole cube emits light.** Check the cube and its group for a `glow_` prefix. Remove the prefix and apply the light-emitting texture only to the intended faces.
- **The model looks bright, but nearby blocks stay dark.** Model light emission controls the brightness of the model faces. Lighting nearby blocks requires a world light source.