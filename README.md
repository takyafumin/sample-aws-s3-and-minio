# sample-aws-s3-and-minio

詳細なドキュメント・技術的注意点・運用例は [docs/index.md](docs/index.md) を参照してください。

ローカルで S3 相当のファイル I/O（署名付き URL を含む）を試すためのサンプルプロジェクトです。
目的は次の通りです。

- MinIO をローカルで立てて S3 互換の動作を確認する。
- TypeScript / Node.js で署名付き URL（PUT/GET）を生成・検証するサンプル実装を作る。
- S3 リソース（バケット等）はコード（CloudFormation / AWS CDK）で管理する。
- docker / devcontainer を使い開発環境を再現可能にする。
- aws cli を MinIO に対して使う手順（ドキュメント）を用意する。

このリポジトリでは、チャットベースでステップを分割して順に実装していきます。

## 要件チェックリスト

- [x] 全体計画を README に記載（このファイル）
- [ ] docker-compose で MinIO を起動する設定
- [ ] .devcontainer による開発コンテナ設定
- [ ] CloudFormation / CDK によるバケット等リソース管理（コード化）
- [ ] TypeScript（Node）で署名付き URL を生成する実装
- [ ] サンプルのアップロード/ダウンロード検証スクリプト
- [ ] aws cli 用ドキュメント（MinIO 向けの例）
- [ ] 簡易テスト（presign→curl PUT/GET）および CI 構成案

## 全体アーキテクチャ（概要）

- Local dev: Docker Compose で MinIO を起動（9000: API, 9001: console）。
- Devcontainer: VS Code の devcontainer を用意し、Node / CDK / AWS CLI が利用可能な開発環境を提供。
- IaC: CloudFormation または AWS CDK (TypeScript) でバケットなどを管理。
- App: TypeScript（@aws-sdk/client-s3 と @aws-sdk/s3-request-presigner）で presign を生成。

※技術的な注意点や選択肢の詳細は `docs/DETAIL.md` を参照してください。

## ステップ分割（各チャットで 1 ステップずつ進めます）

開発の自然な流れに合わせてステップ順を調整しました: まずローカル環境を立て、リソースをコードで作成してから開発環境とアプリ実装に進みます。

1. Docker / MinIO コンテナの雛形作成
   - `docker-compose.yml` を追加し、MinIO を起動できるようにする。
   - 起動手順と初期ユーザー情報を README に追記。
2. CloudFormation / CDK でバケット作成（IaC）
   - `infrastructure/` に CloudFormation テンプレート（YAML）か、AWS CDK (TypeScript) プロジェクトの雛形を追加して、バケット等をコードで管理する。
   - 推奨: TypeScript を使う方針に合わせて AWS CDK（TypeScript）を第一候補とします。理由: 既にアプリ側が TypeScript なので同じ言語でインフラを記述でき、テストや合成（`cdk synth`）が扱いやすい。
   - 代替: CloudFormation テンプレート（YAML）と `aws cloudformation deploy` を使う選択肢も残します。
3. devcontainer 設定
   - `.devcontainer/` を追加し、VS Code で同じ環境（Node / CDK / AWS CLI が使える）を再現できるようにする。
4. TypeScript 実装（署名付き URL）
   - `src/presign.ts` などを実装。presign PUT/GET を発行する。
   - `src/testUpload.ts` で生成した presign を使って PUT/GET を検証。
5. aws cli ドキュメント作成
   - MinIO 向けの `aws --endpoint-url` を使った操作例を追加。
6. テスト / CI
   - ローカルスモークテストスクリプト（presign→curl PUT/GET）、CDK の `synth` / CloudFormation の `validate-template`、TypeScript typecheck を組む。

## 詳細・技術的注意点

技術的な注意点や選択肢、各ステップの補足は `docs/DETAIL.md` にまとめています。
