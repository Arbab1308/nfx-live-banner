# NFX live banner

`nfx-live-banner.html` is one 1920x1080 overlay for YouTube live streams. The disclaimer scrolls at the top, the XM partner code and NFX VIP 2.0 strip plays at the bottom, and everything between is transparent. It works offline.

## Use in OBS
1. Add a Browser source, tick **Local file**, choose `nfx-live-banner.html`.
2. Width 1920, height 1080, custom frame rate 60.
3. Keep it above your chart and camera in the source list.

To change the link, code, VIP lines or disclaimer, edit the `EDIT HERE` lines at the top of the file, then refresh the source in OBS.

`nfx-live-banner.png` is a static 1920x120 version of the bottom strip. Use it as an Image source instead of the overlay, not with it.

## Christmas version
`nfx-live-banner-christmas.html` has the same content and OBS settings with a Christmas design. Show only one of the two at a time.
