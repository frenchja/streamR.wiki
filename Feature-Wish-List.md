* Playlist management.
* Playlist randomization from criteria.
  * Subset by duration time.
  * Intersperse by duration time (short vs. long features).
* Gapless streaming using [ffmpeg's concat filter](https://ffmpeg.org/ffmpeg-filters.html#concat)
* User analytics by graphing [nginx stats](https://github.com/arut/nginx-rtmp-module/wiki/Getting-number-of-subscribers).
  * Geolocation
  * Genre [faceting](http://docs.ggplot2.org/0.9.3.1/facet_wrap.html).
* Text watermarks
* Feature scheduling using cron.
