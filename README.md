# Artwork-and-Stickers
some artwork/designs with a message I really wanted for myself. Explicitly for sharing, remixing and sampling. *Please* fork and distribute and show me what you come up with! :)

## Background

At the 40th Chaos Communication Congress in Hamburg I saw a poster that really touched me. Unfortunately, I never found out who created it, so I did my best to recreate it. This is v1 of the result. Might add more improvements based on feedback later on. 

## What's inside

I took the [CC0 SVG Antifa logo from CCCV](https://git.cccv.de/signs/resources-40c3/-/blob/main/assets/custom/Antifa_logo.svg?ref_type=heads) and remixed it a bit to fit my vision. I scaled it to ~ 256px on a DIN A4 canvas and then rasterized it, upscaled it to ~1800x1800px with Inkscape's "Pixel Art" settings active, so it would keep clear boundaries and not fuzz. 
I exported that as a png and used https://github.com/xyproto/png2svg to turn it back into a "proper" vector graphic again. 

The rest is easy: download and install Jersey 10 font for the pixel-art look as well as the 40c3 color palette from [CCCV's Gitlab](https://git.cccv.de/signs/resources-40c3/-/tree/main/design?ref_type=heads).

I did take a liberty with the color palette and added a "light blue" for the trans flag that's a bit closer to the actual flag's color scheme without feeling completely foreign to the overall palette.

## To Do

It ain't perfect yet, but it's usable I guess. At some point, I'd really love to:

* Add printing guides (Beschnittmarken)
* re-do the whole pixel-art logo. As it is right now, the font uses a 25px square at this size on A3. I feel like the logo should also use "pixels" or rather basic building blocks of 25x25px... but I have no idea how to achieve that.
* clean up layers to it's easier for people to adapt and remix the image
