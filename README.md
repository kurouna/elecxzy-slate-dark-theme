# elecxzy Slate Dark Theme

日本語 | [English](README.en.md)

彩度を抑えたグラファイトブルーの、落ち着いたダークテーマです。テキストエディタ [elecxzy](https://github.com/kurouna/elecxzy) の配色「Slate Dark」を Chrome に移しました。

![新しいタブ](store/screenshot-newtab.png)

![ページの表示](store/screenshot-page.png)

## 配色

| elecxzy の色 | 値 | Chrome で使う場所 |
|---|---|---|
| `titleBarBackground` / `modelineBackground` | `#37404E` | ウィンドウの枠、選んでいないタブ |
| `titleBarForeground` / `modelineForeground` | `#DCE4EC` | 選んでいないタブの文字 (非アクティブなウィンドウでは不透明度 80%) |
| `editorBackground` | `#21262D` | 選んでいるタブ、ツールバー、新しいタブの背景 |
| `editorForeground` | `#D5DBE2` | タブ、ブックマーク、ツールバーの文字とアイコン |
| `minibufferBackground` | `#1B1F24` | アドレスバー (入力中) |
| `minibufferForeground` | `#D5DBE2` | アドレスバーの文字 |
| `editorSelection` / `scrollbarForeground` | `#455775` / `#4A525C` | 使いません (Chrome のテーマでは変えられません) |

## Chrome の制約

- 入力中でないアドレスバーの色は、Chrome がツールバーの色から自動で決めます (Chrome 159 では `#34393F`)。
- シークレットウィンドウには反映されません。
- ウェブページの中の色は変わりません。

## 手元で試す

1. `chrome://extensions` を開き、「デベロッパー モード」をオンにします。
2. 「パッケージ化されていない拡張機能を読み込む」で `theme` フォルダを選びます (Chrome が `theme` に `Cached Theme.pak` を書き込みますが、Git と zip には入りません)。

元に戻すには、`chrome://settings/appearance` でテーマをリセットします。

## ストアに出す zip を作る

`theme/manifest.json` の `version` を上げてから、このフォルダで実行します (ファイル名の版も合わせます)。

```powershell
New-Item -ItemType Directory -Force dist | Out-Null; Compress-Archive -Path theme\manifest.json, theme\icons, theme\_locales -DestinationPath dist\elecxzy-slate-dark-theme-1.0.0.zip -Force
```

ストアに入力する文章と画像は [store/LISTING.md](store/LISTING.md) にあります。

## ライセンス

[MIT](LICENSE)
