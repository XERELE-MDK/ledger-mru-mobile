# Icon — code walkthrough

[← All features](../README.md) · [How it works](FUNCTIONALITY.md)

The source is `app/branding/logo.xcf` (GIMP 3.2, 1024 px, layers Background, Cover, Pages, Ink), exported layer by layer to `app/branding/logo/`. The Android files are generated from those PNGs, never edited by hand:

```bash
python3 app/branding/make_icons.py --android android/app/src/main/res
```

- `drawable-nodpi/ic_launcher_foreground.png`: the book on a transparent 108 dp canvas (432 px), inside the central 66 dp circle.
- `drawable-nodpi/ic_launcher_monochrome.png`: the book's shape with the lines and bars cut out, and the badge disc with the G cut out, for themed icons (Android 13+).
- The Gamunitz badge comes from `app/branding/gamunitz/gamunitz-symbol.png`.
- Background: the colour `ic_launcher_background` (terracotta).
- The `mipmap-*` PNGs are the full icon, for Android 7.
