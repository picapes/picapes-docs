# Labymod Cape Creator

Create custom Labymod-format capes easily with our online Cape Creator. Upload your image, adjust its positioning using the mouse or touch, enlarge the image using scroll or two fingers, and preview the result on a 3D player model before finalizing your design.

Click the **Open Cape Creator** button below to launch the editor.

<script setup>
import IframeModal from '../.vitepress/theme/components/IframeModal.vue'
</script>

<IframeModal
  url="https://picapes-tools.pages.dev/labymod-cape-creator.html"
  title="Cape Creator"
  button-label="Open Cape Creator"
  :showNewTab="false"
/>

## How it works

The editor has two previews. The **canvas** on the left is the flat cape texture, with the cape template shown behind it as a guide. The **3D viewer** on the right shows your cape on a walking player model, and updates automatically. Drag the 3D model to rotate it.

<img src="/assets/docs/tools/labymod-cape-creator-preview.png" style="border-radius: 7px;">

### Positioning your image

- **Move:** drag the image on the canvas with your mouse, finger or pen.
- **Zoom:** scroll the mouse wheel, or pinch with two fingers on touch devices.

When you upload an image, it is automatically scaled to fit the width of the cape.

### Options

| Option | What it does |
| --- | --- |
| **Upload image** | Choose an image file from your device to use as the cape design. |
| **Filler Background color** | Pick the color used to fill the cape behind your image. Useful if your image has transparent areas or doesn't cover the whole canvas. |
| **Filler Background visible** | Turns the background color on or off. When off, the cape stays transparent wherever your image doesn't cover it. |
| **Smooth scaling** | Off by default, which keeps pixel art sharp when resized. Turn it on for photos or detailed artwork so resizing looks smoother. |
| **Mirror edges (fill empty spots)** | Repeats your image in every direction, flipping every other copy so the seams line up. Use it to fill empty areas when the image is smaller than the cape or has been moved off-center. |
| **Fix bottom part** | Fills in the cape's underside (the bottom face). If your image has an extra row of pixels below the standard cape area, that row is used. Otherwise, a mirrored copy of the cape's bottom front edge is used. |
| **Back effect** | Changes how the back of the cape (the panel that faces away from the player) looks. **None** leaves it as is, **Blur** softens it, **Pixelate** turns it into large blocky pixels, **Black** fills it solid black, **Filler Color** fills it with your Filler Background color, and **Transparent** makes it see-through. |
| **Flip horizontally** | Mirrors the image left to right. |
| **Flip vertically** | Mirrors the image upside down. |
| **Load skin** | Type a Minecraft username to load that player's skin in the 3D viewer, so you can see how the cape looks on your own character. This only changes the preview, not the cape file. |
| **Download cape** | Saves the finished cape. |

> [!NOTE] 💡 TIP
> While editing, the canvas shows your image slightly see-through so you can line it up with the template. The downloaded file is always fully opaque, so it won't look faded.

Once you're happy with your design, click **Download cape** and export your finished cape. It's ready to be submitted to PiCapes!
