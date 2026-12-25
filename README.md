# NFX live banner

Animated 1920x120 bottom strip for YouTube live streams: XM partner code and NFX VIP 2.0. One file, works offline.

## Use in OBS
1. Add a Browser source, tick **Local file**, choose `nfx-live-banner.html`.
2. Width 1920, height 120, custom frame rate 60.
3. Place it at the bottom of the scene.

To change links, codes or text, edit the `EDIT HERE` lines at the top of the file, then refresh the source in OBS.

## Static version
`nfx-live-banner.png` (1920x120) shows the main points at once without animation. Add it in OBS as an Image source. Use either the PNG or the animated banner, not both.

## Disclaimer strip
`nfx-disclaimer-strip.html` is a scrolling 1920x44 strip for the top of the stream. Add it as its own Browser source: width 1920, height 44, custom frame rate 60. Edit the messages at the top of the file.
