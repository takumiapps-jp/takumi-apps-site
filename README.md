# Takumi Apps 共通サイト（GitHub Pages 用）

3アプリ（日本茶手帳・祇園お座敷遊び・盆栽日記）のサポートページと、各アプリのプライバシーポリシー・利用規約をまとめた静的サイトです。GitHub Pages で公開する前提で作ってあります（SHOYAMA決定 2026-12-06）。

## サイト構成

| ファイル | 内容 |
|---|---|
| `index.html` | トップ（日本語）：Takumi Apps サポートページ。3アプリの一覧と各ポリシーへのリンク、問い合わせ先 |
| `en/index.html` | トップ（英語） |
| `tea/index.html` / `tea/en/index.html` | 日本茶手帳 プライバシーポリシー・利用規約（日本語／英語） |
| `ozashiki/index.html` / `ozashiki/en/index.html` | 祇園お座敷遊び プライバシーポリシー・利用規約（日本語／英語） |
| `bonsai/index.html` / `bonsai/en/index.html` | 盆栽日記 プライバシーポリシー・利用規約（日本語／英語） |
| `assets/style.css` | 共通スタイル |

各ページの右上に言語切替リンク（日本語／English）があります。本文の正文は日本語版です。

## 公開手順（SHOYAMA の GitHub アカウントで実施）

1. **リポジトリを作成する**
   - GitHub にログインし、新規リポジトリを作成する（例：リポジトリ名 `takumi-apps-site`）。
   - 公開範囲は **Public** にする（GitHub Pages の無料公開に必要）。
2. **このフォルダの中身をアップロードする**
   - `takumi-apps-site/` フォルダの中身一式（`index.html`、`en/`、`tea/`、`ozashiki/`、`bonsai/`、`assets/`）をリポジトリのルートに置く。
   - Web 画面の「uploading an existing file」でも、Git での push でもよい。この README.md 自体は置いても置かなくてもよい。
3. **GitHub Pages を有効化する**
   - リポジトリの Settings → Pages を開く。
   - Source を「Deploy from a branch」、Branch を `main`、フォルダを `/ (root)` にして Save。
   - 数分で公開される。
4. **公開 URL を確認する**
   - URL の形は `https://<GitHubユーザー名>.github.io/<リポジトリ名>/` です。
   - 例（リポジトリ名が `takumi-apps-site` の場合）：
     - トップ（サポート）：`https://<ユーザー名>.github.io/takumi-apps-site/`
     - 日本茶手帳：`https://<ユーザー名>.github.io/takumi-apps-site/tea/`
     - 日本茶手帳（英語）：`https://<ユーザー名>.github.io/takumi-apps-site/tea/en/`
     - 祇園お座敷遊び：`https://<ユーザー名>.github.io/takumi-apps-site/ozashiki/`
     - 盆栽日記：`https://<ユーザー名>.github.io/takumi-apps-site/bonsai/`
   - 全ページが開けること、言語切替リンクが正しく遷移することを確認する。

## 公開前にやること

- **施行日・最終更新日の設定**：各アプリのページには現在「本ページの公開日（公開時に日付を設定します）」と表示してあります。公開日に合わせて、実際の日付（例：2026年○月○日）に書き換えてください（日本語版・英語版の両方、プライバシーポリシーと利用規約の両方）。
- **内容の最終確認**：課金内容・価格がストア申請内容と一致しているか、各アプリの下書き側の「公開前に確認・差し替える項目」もあわせて確認してください。
  - お茶：`~/workspace/goals/japanese-tea-app/files/tea-app-privacy-policy/tea-app-privacy-policy.md`
  - お座敷：`~/workspace/goals/ozashiki-asobi-app/files/ozashiki-privacy-policy/ozashiki-privacy-policy.md`
  - 盆栽：`~/workspace/goals/bonsai-care-app/files/bonsai-privacy-policy/bonsai-privacy-policy.md`

## URL が確定したらやること

1. **各アプリに URL を設定する**
   - お茶：Capacitor プロジェクトの `src/billing/config.ts` の `PRIVACY_POLICY_URL` に、お茶ページの URL（日本語版 `.../tea/`）を設定し、再 sync する。
   - 盆栽：同様に `src/billing/config.ts` の `PRIVACY_POLICY_URL` に盆栽ページの URL を設定し、再 sync する。
   - お座敷：アプリ内のポリシーリンク先にお座敷ページの URL を設定する。
2. **App Store Connect に登録する**：各アプリのレコードに、プライバシーポリシー URL とサポート URL（トップページ）を登録する。
3. **チェックリストを更新する**：各アプリのストア公開準備チェックリストの「プライバシーポリシー公開 URL」項目を完了にする。
   - お茶：`tea-app-store-launch-checklist.md`
   - お座敷：`ozashiki-release-checklist.md`
   - 盆栽：`bonsai-app-store-launch-checklist.md`
4. **実行計画書のフェーズ1を進める**：`launch-execution-plan.md` のフェーズ1（ポリシー公開 URL）の完了条件は「3アプリ分の URL がブラウザで開けて、各アプリに設定済み」です。

## 更新のしかた

ポリシーを改定したら、このフォルダの HTML を直してリポジトリに反映し、ページ内の「最終更新日」を新しい日付に変えてください。重要な変更はアプリ内または公開ページでお知らせする運用です（各ポリシー第8条／変更条項のとおり）。
