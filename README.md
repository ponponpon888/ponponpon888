# Shingo Kumon（公門 慎吾）

### AI Product Engineering — 現場の業務課題を、動くサービスに。

ホテル・旅館の運営経験を生かし、WebサービスとAIを活用した業務機能を企画・開発しています。  
Next.js・TypeScriptを中心に、利用者向け画面から管理画面、外部API連携、本番運用まで取り組んでいます。

**[作品・設計を見る](https://github.com/ponponpon888/ponponpon888/blob/main/PORTFOLIO.md)** · **[Webサイト](https://www.shingokumon.com)** · **[開発の相談](https://www.shingokumon.com/contact)** · [X](https://x.com/shingo_kumon)

---

## はじめての方へ

| 知りたいこと | おすすめの入口 |
| --- | --- |
| どんなサービスを作っているか | [ポートフォリオ：サービス実績](https://github.com/ponponpon888/ponponpon888/blob/main/PORTFOLIO.md#サービス実績を見る) |
| コード・設計を確認したい | 下の「公開コードから見る代表作」 |
| 開発や業務改善を相談したい | [お問い合わせ](https://www.shingokumon.com/contact) |

## サービス実績

| プロダクト | 解決したい課題・開発内容 | 担当 |
| --- | --- | --- |
| [SHARENAIL](https://sharenail.com) | ネイリストと面貸しサロンのマッチング。登録・見学の導線、自動メール、運営画面 | 技術面の共同創業者 |
| [Hanami Nail](https://hanaminail.com) | 訪日客向けネイルサロン検索。英語コンテンツ、構造化データ、予約受付、掲載オンボーディング | 企画・開発 |
| MUSUBU | LINE × AIの予約SaaS。マルチテナント、店舗別ナレッジ、業種別の機能構成 | 企画・開発・運営 |

サービスの本番コードは非公開です。[作品紹介](https://github.com/ponponpon888/ponponpon888/blob/main/PORTFOLIO.md)から概要と公開技術事例をご覧いただけます。

## 公開コードから見る代表作

### [SUMI Orchestrator](https://github.com/ponponpon888/sumi-orchestrator-oss)
**AI支援開発の「どこまで終わったか」「次に何をするか」を管理するCLI。**  
Git・CI・Vercel・Supabaseをまたぐ状態管理、完了条件と証跡、引き継ぎの設計を公開しています。READMEに同梱データのデモ手順があります。

### [AI Workforce](https://github.com/ponponpon888/ai-workforce)
**AIを使った開発の運用ルール・フック・検証キット。**  
SQL、秘密情報、設定変更、破壊的操作へのガードレールと、止める／通す両方の検証を扱います。公開用に書き起こした構成で、制約と測定結果も掲載しています。  
解説記事：[Claude Code の deny を Windows 実機で測ったら、思っていたより効いていなかった（Zenn）](https://zenn.dev/shingokumon/articles/95dff2530556ce)

### [IRレビュー・翻訳エージェント](https://github.com/ponponpon888/ir-review-agent)
**数値・用語の検査と、LLMによる文意レビューを分離する文書処理ツール。**  
Python / FastAPI。型による応答検証、未処理区間の明示、APIキーなしで動く検査経路を用意しています。

[各作品の見どころ・読む順番](https://github.com/ponponpon888/ponponpon888/blob/main/PORTFOLIO.md#コードと設計を読む)

**その他の公開プロジェクト：**  
[町工場の見積アシスタント](https://github.com/ponponpon888/mfg-quote-assistant) — 製造業の書類から根拠つきで答え、見積の下書きを作るデモ（[デモを見る](https://mfg-quote-assistant.vercel.app)）  
[SUMI Guard](https://github.com/ponponpon888/sumi-guard) — 実行イベントとOS観測を照合するローカル監視の試作  
[SUMI Trade](https://github.com/ponponpon888/sumi-trade) — DEXデータを使った紙上売買の実験

## 技術と開発方針

| 分野 | 主な技術 |
| --- | --- |
| Webアプリ | TypeScript / Next.js / React |
| データ・基盤 | Supabase / PostgreSQL / RLS / Vercel |
| 外部連携 | LINE Messaging API / Claude API / Resend |
| ツール・自動化 | Python / PowerShell / GitHub |

AIを実装・調査・検証の補助に活用し、要件整理・設計判断・変更内容の確認を担当します。  
動作することに加えて、**何を検証し、何が未検証かを説明できること**を大切にしています。

## 開発のご相談

Webサービス・管理画面の開発、LINE・AI連携、既存サービスの改善、AI支援開発の運用整備に対応します。

千葉県船橋市を拠点に、個人事業主 **shingokumon** として活動しています。  
**業務委託・フルリモート。2026年10〜12月は週2〜3日、2027年1月〜週5日。**

**[お問い合わせはこちら](https://www.shingokumon.com/contact)** · **[Slackでの問い合わせはこちら](https://www.shingokumon.com/contact#slack)**（Slackのアカウントは不要です。お返事はメールでお送りします）  
目的・現在の課題・希望時期・予算感をお知らせください。
