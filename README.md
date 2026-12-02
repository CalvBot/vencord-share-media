# ShareMedia

A Vencord plugin. `/share <link>` posts the video, GIF or images from a post on X or a pin on Pinterest as files.

```
/share https://x.com/i/status/1234567890123456789
/share https://pin.it/5Sk3k1Qkh
```

## Install

Get it with the
[Vencord Plugin Installer](https://github.com/CalvBot/vencord-plugin-installer/releases/latest).

## Good to know

- GIFs from X need [ffmpeg](https://ffmpeg.org/) (`winget install Gyan.FFmpeg`). Without it, or if the
  GIF would be over 10 MB, the plugin posts an MP4 instead.
- Posts you can only see when logged in to X don't work.
- Pinterest GIFs are posted as the GIF file as is, so a big one can be over Discord's upload limit.
