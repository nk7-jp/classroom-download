# File Download for Google Classroom

Google Classroom の配布資料（PDF・Word など）をワンクリックで保存できるChrome拡張。Chromeウェブストアで一般公開している。

- ストア：https://chromewebstore.google.com/detail/file-download-for-google/gfgojammcmfoeklgfkjcchhhfjildnae
- ストアのID：`gfgojammcmfoeklgfkjcchhhfjildnae`

## フォルダ構成

```
extension/
  manifest.json   … 拡張全体の設定。バージョンはここ
  background.js   … ダウンロード処理（downloads 権限）
  content.js/css  … Classroom のページに保存ボタンを出す
  viewer.js       … Drive のビューアで開いたファイル用
  _locales/       … 表示する文字（言語ごとの messages.json）
  icons/
store/
  listing.md      … Chrome ウェブストアに貼る説明文（言語別）
```

## 表示する文字（多言語対応）

ボタンやお知らせの文字はコードに直接書かず、`extension/_locales/<言語>/messages.json` に置いている。Chrome の言語設定に合う言語が自動で使われ、無い言語のときは英語（`default_locale: en`）になる。

- 文字を直す・足すときは、9言語（ja, en, zh_CN, zh_TW, ko, es, fr, de, pt_BR）すべての `messages.json` に同じキーを入れる
- コードからは `chrome.i18n.getMessage("キー")` で読む。manifest.json では `__MSG_キー__`
- 拡張の名前と短い説明は `extName`・`extDescription`（名前は75文字、短い説明は132文字まで）
- ストアの「詳しい説明」は `store/listing.md` を見て、ダッシュボードで言語ごとに貼る

## 更新のしかた

1. `extension/` の中のファイルを直す
2. `extension/manifest.json` の `version` を上げる（例：1.2.0 → 1.2.1）
3. `CHANGELOG.md` のいちばん上に「## バージョン — 日付」と変更点を足す（nk7.jp の Tools ページとリリースノートに出る）
4. main に push する

version が上がっていれば GitHub Actions（`.github/workflows/release.yml`）が zip を作ってリリースに付け、Chrome ウェブストアにアップロードして審査に出す（Secrets が設定してあるときだけ）。version を上げずに push した場合は、コードが保存されるだけ。

### ストア提出に使う Secrets

| 名前 | 中身 |
|---|---|
| `CWS_CLIENT_ID` | Google Cloud の OAuth クライアントID |
| `CWS_CLIENT_SECRET` | 同じクライアントのシークレット |
| `CWS_REFRESH_TOKEN` | `https://www.googleapis.com/auth/chromewebstore` で取ったリフレッシュトークン |
| `CWS_PUBLISHER_ID` | デベロッパーダッシュボードの「アカウント」に出るパブリッシャーID |

NK7 Tools と同じ値を使える。

## 手元で試すとき

chrome://extensions →「デベロッパー モード」をオン →「パッケージ化されていない拡張機能を読み込む」で `extension/` フォルダを選ぶ。ストア版はOFFにしておく。

## プライバシーポリシー・利用規約

- プライバシーポリシー：https://nk7.jp/policy/privacy/classroom-download/
- 利用規約：https://nk7.jp/policy/app-terms/

## ライセンス

[MIT License](LICENSE)
