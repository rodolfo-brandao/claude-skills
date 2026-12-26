---
name: "xteink-x3-wallpaper"
description: Converts an image into a grayscale BMP wallpaper (sleep screen) for the XTEINK X3 e-reader (528×792), or the X4 (480×800) on request. Use when the user sends an image and asks for a wallpaper, sleep screen, or lock screen for their XTEINK, X3, or X4, or when a custom sleep image doesn't show up on the device.
argument-hint: "[image-path]"
model: opus
effort: medium
---

## Target specifications

- X3: **528×792 px**, portrait. (X4, if the user asks: 480×800.)
- Format: **uncompressed BMP, 8-bit grayscale** (Pillow's `L` mode). The most common cause of "image doesn't show up" is a BMP with the wrong encoding (PNG renamed to .bmp, compressed or paletted BMP) or the wrong dimensions.
- The screen is grayscale e-ink, with no color.

## Workflow

1. Locate the uploaded image (attachments or `/mnt/user-data/uploads/`) and confirm the original size with Pillow.
2. Choose the framing. By default, generate **contain** (whole image, with margins). Also generate **fill** (crops to the center to cover the screen) when cropping won't ruin the content. If fill would cut off text or important elements (image narrower or wider than 528:792 with text near the edges), deliver only contain and explain why.
3. Margin color for contain: use the color of the image's own corner pixel (`src.getpixel((5, 5))`), so that no bars are visible. Use pure black only if the corner is not a uniform background.
4. Grayscale conversion, depending on the type of image:
   - **Pixel art** (small, sharp images, such as game screenshots): upscale 2× with `Image.NEAREST` first, then downscale/fit with `LANCZOS`. Apply `ImageOps.autocontrast(..., cutoff=1)` after converting to `L`.
   - **Photo or regular artwork**: `LANCZOS` directly and light `autocontrast`.
   - **Light (or colored) text on a dark background**: convert using the **lightest channel** of each pixel (`ImageChops.lighter(lighter(r, g), b)`), not the standard luminance. This way, words in red or other saturated colors don't look faded in grayscale. Do not use autocontrast here.
5. Keep the image's original orientation. Do not rotate it, even if the text is sideways, because the user may have done that on purpose. Offer to rotate it if it looks odd.
6. Save to `/mnt/user-data/outputs/<name>_x3_<contain|fill>.bmp` with `format="BMP"`. Reopen the file and verify the 528×792 size, `L` mode, and BMP format.
7. Check visually: build a preview PNG (side by side, if there are two versions) and open it with Read. Only deliver after looking at it. Read can't open BMP, which is why you use the PNG.
8. Deliver with `SendUserFile` (`display: attach`), with a short caption indicating what each version is.

## Base script

```python
from PIL import Image, ImageOps, ImageChops
W, H = 528, 792
src = Image.open(SRC).convert("RGB")
bgc = src.getpixel((5, 5))

def to_gray(im, mode):
    if mode == "light_on_dark":          # light/colored text on a dark background
        r, g, b = im.split()
        return ImageChops.lighter(ImageChops.lighter(r, g), b)
    g = im.convert("L")
    return ImageOps.autocontrast(g, cutoff=1)  # pixel art / photo

if PIXEL_ART:
    src = src.resize((src.width*2, src.height*2), Image.NEAREST)

# contain
s = min(W/src.width, H/src.height)
c = src.resize((round(src.width*s), round(src.height*s)), Image.LANCZOS)
canvas = Image.new("RGB", (W, H), bgc)
canvas.paste(c, ((W-c.width)//2, (H-c.height)//2))
to_gray(canvas, MODE).save(OUT_CONTAIN, format="BMP")

# fill
s = max(W/src.width, H/src.height)
f = src.resize((round(src.width*s), round(src.height*s)), Image.LANCZOS)
l, t = (f.width-W)//2, (f.height-H)//2
to_gray(f.crop((l, t, l+W, t+H)), MODE).save(OUT_FILL, format="BMP")
```

Run Python scripts with `python3 -I`, from a file kept outside the images folder.

## Final message (short)

- Name(s) of the file(s) and what each version does.
- How to use: copy the BMP to the SD card and set the sleep screen to **Custom** in the X3's settings. The image only appears when the reader goes to sleep. This may vary between the original firmware and community firmwares.
- Offer alternatives: pure black and white, dithering or 16 gray levels, rotating the image, different framing.
- Do not claim to remember previous conversations about the X3 if you don't have the context at hand. Use the settings above as the default.
