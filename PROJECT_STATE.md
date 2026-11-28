# PROJECT STATE — 2026-11-28

## Status
本番公開済み。ChatGPT / Claude / Gemini の独立レビュー、機械監査、GitHub Actions、本番HTTP確認まで完了。

## 完了済み
- 日本語SEO titleと主要ナビを整理
- guide ハブ新設、人物・歴史・概念・科学の内部導線を補強
- Memory Explorerを実動化し、キーボード操作・aria-liveへ対応
- モバイルメニューのフォーカス管理、Escape、Tab制御を改善
- ヒーロー動画に再生/一時停止と reduced-motion 対応を追加
- science / quantum にAPA・PubMed・Stanford Encyclopedia of Philosophy資料を追加
- アーカーシャ、集合的無意識、ブラヴァツキー、ベサントの参照資料を強化
- NASA Hubble Deep Fields の旧404 URLを公式現行URLへ修正
- トップ画像の作者・元ページ・ライセンス・改変表示を整備
- 無関係なサイトワイドリンク群を縮小
- 深いURLでも404のCSS/主要リンクが壊れないよう修正
- GitHub Pagesは _site に公開ファイルだけをステージして配信
- Pages artifact索引遅延対策として upload 後の待機を追加
- Search Console確認ファイルを維持
- sitemap / canonical / title / description / H1 / 内部リンクを監査
- ローカルのクロスレビュー一時ファイルを .gitignore 対象へ追加

## 最終検証
- HTML: 35
- sitemap: 33 URL
- 最終機械監査: 0 issues
- GitHub Actions Pages: success
- 本番トップ / guide / science / 404 / Search Console確認ファイル: 確認済み
- 追加出典4ページ: 本番反映確認済み

## 編集原則
- 史実、原典の主張、現代解釈、個人的信念、科学的知見を区別する
- アカシックレコードを科学的に実証済みとは表現しない
- 既存Search Consoleプロパティ、確認ファイル、canonical基底を維持する
- redirect alias future-and-free-will はsitemapに入れない

## 今後
現在の公開版を完成版の基準とする。追加改良は新規コンテンツや実測パフォーマンス改善として別フェーズで扱う。
