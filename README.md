# AI業務改善スターターキット

中小企業向けに、AI導入の無料診断、業務改善提案、AIテンプレ納品、成果測定、継続支援までを一貫して運用するためのWebアプリです。

個人事業主が「無料診断 → 5万円モニター導入 → 30万円通常導入 → 月額5万円改善サポート」へつなげることを想定しています。AIは何でも完全自動化するものではなく、メール返信、議事録、見積・提案書、現場報告書などの下書き作成と整理を補助します。最終判断は必ず人間が行います。

## 技術スタック

- Next.js App Router
- TypeScript
- Tailwind CSS
- shadcn/ui風コンポーネント設計
- lucide-react
- OpenAI API
- localStorage
- ブラウザ印刷/PDF保存
- Vercelデプロイ想定

## セットアップ

```bash
npm install
npm run dev
npm run build
```

ローカルでは通常 [http://localhost:3000](http://localhost:3000) で確認できます。

## 環境変数

`.env.example` を参考に `.env.local` を作成します。

```bash
OPENAI_API_KEY=
NEXT_PUBLIC_CONTACT_EMAIL=example@example.com
NEXT_PUBLIC_GOOGLE_FORM_URL=
NEXT_PUBLIC_NOTION_TEMPLATE_URL=
NEXT_PUBLIC_SPREADSHEET_TEMPLATE_URL=
NEXT_PUBLIC_GITHUB_REPO_URL=
NEXT_PUBLIC_VERCEL_PROJECT_URL=
```

`OPENAI_API_KEY` が未設定でも、各AIツールはモック出力で動作します。APIキーは `/api/generate` のサーバー側だけで利用し、クライアント側には露出しません。

## GitHub管理

GitHubではコード管理、変更履歴、GitHub Actionsによるビルド確認を行います。

手順:

1. GitHubで新しいリポジトリを作成する
2. ローカルプロジェクトをgit初期化する
3. `.env.local` がGitに含まれていないことを確認する
4. 初回コミットする
5. GitHubにpushする
6. mainブランチをVercelに接続する
7. APIキーや機密情報はGitHubに絶対にコミットしない

```bash
git init
git add .
git status
git commit -m "Initial commit"
git branch -M main
git remote add origin <YOUR_GITHUB_REPOSITORY_URL>
git push -u origin main
```

`.gitignore` では `.env`、`.env.local`、`.env.*.local`、`.next`、`node_modules`、`.vercel` などを除外しています。

## GitHub Actions

`.github/workflows/ci.yml` を用意しています。

- mainブランチへのpush時に実行
- pull request時に実行
- Node.js 20を使用
- `npm ci` を実行
- lintスクリプトがあれば `npm run lint --if-present` を実行
- `npm run build` を実行
- ビルドエラーがあればCIが失敗

## Vercelデプロイ

1. Vercelにログイン
2. GitHubリポジトリをImport
3. Framework PresetはNext.jsを選択
4. Build Commandは通常 `npm run build`
5. Output DirectoryはNext.js標準設定のまま
6. Environment Variablesを設定
7. Deploy
8. 発行されたURLを営業資料やGoogleフォームに掲載

Vercelに設定する環境変数:

```bash
OPENAI_API_KEY=
NEXT_PUBLIC_CONTACT_EMAIL=
NEXT_PUBLIC_GOOGLE_FORM_URL=
NEXT_PUBLIC_NOTION_TEMPLATE_URL=
NEXT_PUBLIC_SPREADSHEET_TEMPLATE_URL=
```

注意:

- `OPENAI_API_KEY` はサーバー側だけで使います。
- `NEXT_PUBLIC_` が付く変数はブラウザに公開されます。
- 秘密情報には `NEXT_PUBLIC_` を付けないでください。
- `.env.local` はGitHubにpushしないでください。
- 本番用の値はVercelのEnvironment Variablesに設定してください。

## Googleフォーム連携

MVPではGoogleフォームAPI連携は行わず、CTAからGoogleフォームURLへ遷移します。`NEXT_PUBLIC_GOOGLE_FORM_URL` が未設定の場合は、`NEXT_PUBLIC_CONTACT_EMAIL` 宛のmailtoリンクにフォールバックします。

Googleフォーム項目:

- 会社名
- 担当者名
- メールアドレス
- 電話番号
- 業界
- 従業員数
- 困っている業務
- AI導入で不安なこと
- 希望日時 第1希望
- 希望日時 第2希望
- 希望日時 第3希望
- 無料診断で相談したい内容

運用手順:

1. Googleフォームを作成
2. 回答先をGoogleスプレッドシートに設定
3. フォームURLを取得
4. `.env.local` の `NEXT_PUBLIC_GOOGLE_FORM_URL` に設定
5. VercelのEnvironment Variablesにも設定
6. アプリのCTAからフォームへ遷移することを確認

## Googleスプレッドシート運用

`/templates` からCSVをダウンロードし、Googleスプレッドシートにインポートして使います。

テンプレート:

- `public/templates/sales-list-template.csv`: 営業リスト管理
- `public/templates/diagnosis-management-template.csv`: 無料診断申込と提案管理
- `public/templates/client-management-template.csv`: 受注後の顧客・納品管理
- `public/templates/results-tracker-template.csv`: 成果測定と月額提案管理

インポート手順:

1. Googleスプレッドシートを新規作成
2. ファイル > インポート > アップロード
3. CSVを選択
4. 「新しいシートを挿入する」または「スプレッドシートを置換する」を選択
5. ステータス列をプルダウン化すると運用しやすくなります

ステータス例:

- 未送信
- フォーム送信済
- 電話済
- 無料診断予定
- 提案済
- 受注
- 失注
- 保留

## Notion運用

`/notion-template` に、顧客別の納品管理テンプレートを用意しています。コピーしてNotionに貼り付けてください。`NEXT_PUBLIC_NOTION_TEMPLATE_URL` を設定している場合は、Notionテンプレートを開くボタンも表示されます。

Notionで管理するもの:

- 顧客基本情報
- 業務診断結果
- AIテンプレ一覧
- AI利用ルール
- 打ち合わせメモ
- 改善履歴
- 次回アクション
- 成果測定
- 月額サポート提案状況

Notionテンプレート本文:

```md
# 顧客名：
# 契約プラン：
# 契約日：
# 担当者：
# 連絡先：
# 業界：
# 従業員数：

## 1. 顧客の主な課題
- 
- 
- 

## 2. AI化対象業務
- メール返信
- 議事録
- 見積・提案書
- 現場報告書
- その他：

## 3. 納品物チェックリスト
- [ ] 業務診断レポート
- [ ] AI化優先度表
- [ ] メール返信AIテンプレ
- [ ] 議事録AIテンプレ
- [ ] 見積・提案書AIテンプレ
- [ ] 現場報告書AIテンプレ
- [ ] AI利用ルール
- [ ] 社員向け説明
- [ ] 改善提案レポート
- [ ] 成果測定

## 4. AI利用ルール
- 個人情報・機密情報は匿名化する
- AI出力は下書きとして扱う
- 最終判断は人間が行う
- 法務・税務・契約・医療判断には使わない

## 5. 打ち合わせメモ
### 日付：
### 内容：
### 決定事項：
### 次回アクション：

## 6. 成果測定
### 導入前：
### 導入後：
### 削減時間：
### 削減コスト：
### 月額サポート提案状況：

## 7. 次回対応
- 
```

## Make/Zapier活用例

アプリ内ではMake/Zapier API連携は実装していません。まずは運用設計として利用します。

例1:

Googleフォームに無料診断申込
↓
Googleスプレッドシートに追加
↓
自分にGmail通知
↓
Notionに顧客ページ作成

例2:

診断実施後
↓
提案日をGoogleスプレッドシートに記録
↓
3日後にフォロー通知

例3:

受注後
↓
Notionに納品管理ページ作成
↓
30日後に成果測定リマインド

## アナリティクス

`lib/analytics.ts` は現在 `console.log` でイベントを記録します。後からGoogle AnalyticsやVercel Analyticsに差し替えやすい構造です。

イベント:

- `cta_click`
- `diagnosis_start`
- `diagnosis_complete`
- `pricing_view`
- `report_print`
- `sales_sheet_print`
- `template_download`
- `notion_template_copy`
- `tool_generate`
- `results_calculated`

## 営業運用フロー

1. VercelでデモURL公開
2. Googleスプレッドシートで営業リスト作成
3. フォーム営業/電話
4. Googleフォームで無料診断受付
5. アプリで診断
6. `/report` で提案書作成
7. 5万円モニター提案
8. Notionで納品管理
9. `/results-tracker` で成果測定
10. 月額サポート提案

## 主要ページ

- `/`: 営業LP
- `/dashboard`: デモ用ダッシュボード
- `/diagnosis`: 業務診断
- `/diagnosis/result`: 診断結果
- `/report`: 顧客提出用レポート
- `/pricing`: 料金
- `/deliverables`: 納品物
- `/templates`: CSVテンプレート
- `/notion-template`: Notion納品管理テンプレート
- `/integrations`: 外部連携ガイド
- `/sales-sheet`: A4営業資料
- `/results-tracker`: 成果測定
- `/sales-script`: 15分無料診断スクリプト
- `/contract-checklist`: 契約前チェックリスト
- `/onboarding`: 導入後30日プログラム

## セキュリティ注意

- APIキーをGitHubに上げないでください。
- `OPENAI_API_KEY` に `NEXT_PUBLIC_` を付けないでください。
- 個人情報・機密情報を入力しないでください。
- AI出力は下書きです。
- 最終判断は人間が行ってください。
- 法務、税務、契約、医療判断には使わないでください。
- 顧客導入時はNDAや業務委託契約を検討してください。
- 無料版AIに社内秘密をそのまま入れる運用は避けてください。
