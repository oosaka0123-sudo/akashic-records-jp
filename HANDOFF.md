# HANDOFF — 2026-11-28

本番: https://oosaka0123-sudo.github.io/akashic-records-jp/
リポジトリ: oosaka0123-sudo/akashic-records-jp
正本ブランチ: main

## 現在の構成
- 静的HTML / CSS / JS
- GitHub Actions → GitHub Pages
- workflow が _site に公開対象だけをコピーして配信
- Search Console確認ファイルは公開対象に含める

## 完了したクロスレビュー
ChatGPT・Claude Code・Gemini Webで独立監査し、共通指摘とコード上で確認できた欠陥を優先して修正した。
Gemini CLIはGoogle側の旧クライアント拒否があったためWeb経路を使用。
Claudeの最終再レビューは応答待ちが長かったため、初回レビューと機械監査を採用した。

## 公開確認
- Pages workflow success
- トップ 200
- /guide/ 200
- /science/ 200
- Search Console確認ファイル 200
- 未知の深いURLはカスタム404
- アーカーシャ / 集合的無意識 / ブラヴァツキー / ベサントの追加出典を本番確認

## 04について
作業端末 ks04 はオンライン。
Remote Desktop Commanderは2026-11-28時点で月間利用上限に達したため、端末側の最終ローカル整理のみ直接操作不能。
GitHub正本は完成状態で、レビュー一時ファイルは .gitignore 対象に追加済み。04で次回 main を pull すれば一時ファイル群は作業ツリー上で無視される。

## 維持ルール
- GSCの既存設定を作り直さない
- canonical基底URLを変えない
- redirect aliasをsitemapへ入れない
- 史実・信念・科学的評価を混同しない
