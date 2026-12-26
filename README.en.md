# elecxzy Slate Dark Theme

[日本語](README.md) | English

A calm dark theme in low-saturation graphite blue, bringing the "Slate Dark" colors of the [elecxzy](https://github.com/kurouna/elecxzy) text editor to Chrome.

![New Tab page](store/screenshot-newtab.png)

![Browsing a page](store/screenshot-page.png)

## Colors

| elecxzy color | Value | Used in Chrome for |
|---|---|---|
| `titleBarBackground` / `modelineBackground` | `#37404E` | Window frame, background tabs |
| `titleBarForeground` / `modelineForeground` | `#DCE4EC` | Background tab text (80% opacity in inactive windows) |
| `editorBackground` | `#21262D` | Active tab, toolbar, New Tab page background |
| `editorForeground` | `#D5DBE2` | Tab, bookmark and toolbar text and icons |
| `minibufferBackground` | `#1B1F24` | Address bar (while typing) |
| `minibufferForeground` | `#D5DBE2` | Address bar text |
| `editorSelection` / `scrollbarForeground` | `#455775` / `#4A525C` | Not used (Chrome themes cannot change these) |

## Chrome limitations

- When you are not typing in it, Chrome picks the address bar color from the toolbar color (`#34393F` in Chrome 159).
- The theme does not apply to Incognito windows.
- Colors inside web pages do not change.

## Try it locally

1. Open `chrome://extensions` and turn on Developer mode.
2. Click "Load unpacked" and choose the `theme` folder. (Chrome writes `Cached Theme.pak` into it; Git and the zip leave it out.)

To go back, reset the theme in `chrome://settings/appearance`.

## Build the zip for the store

Raise `version` in `theme/manifest.json`, then run this in this folder (update the version in the file name too).

```powershell
New-Item -ItemType Directory -Force dist | Out-Null; Compress-Archive -Path theme\manifest.json, theme\icons, theme\_locales -DestinationPath dist\elecxzy-slate-dark-theme-1.0.0.zip -Force
```

Store listing text and images are in [store/LISTING.md](store/LISTING.md).

## License

[MIT](LICENSE)
