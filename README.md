# site-tana（TANA 公開ページの原本）

Firefox 拡張機能「tana（TANA）」の GitHub Pages 公開用静的ページの原本。ソースコードは置かず、公開ページと Issues（フィードバック受付）専用とする。

## 公開手順（GitHub Pages・無料）
1. GitHub でパブリックリポジトリ `wanko0dog-ctrl/tana` を作成する。
2. 以下のファイルをそのリポジトリの `main` ブランチ（ルート）に置く。
   - `index.html`（トップ・AMO ホームページ / 拡張機能内ヘルプ遷移先）
   - `guide-ja.html` / `guide-en.html`（日本語・英語 ユーザーガイド）
   - `privacy.html`（プライバシーポリシー）
   - `feedback.html`（フィードバック・不具合報告案内）
3. リポジトリの **Settings › Pages** で、Source を `Deploy from a branch`、Branch を `main` / `/ (root)` にして保存する。
4. `https://wanko0dog-ctrl.github.io/tana/` と各ページが表示されることを確認する。
