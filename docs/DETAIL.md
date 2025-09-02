# 技術的詳細・補足

## 開発上の注意点

- MinIO を使う場合、SDK の S3Client は endpoint を明示し、forcePathStyle: true を指定します。
- ブラウザで直接 presigned URL を使う場合はバケットの CORS 設定が必要になることがあります。
- 大きなオブジェクトを扱う場合は multipart upload と presign の扱いを別途検討します。

## ステップ選択肢（運用例）

- A: ステップ1 — `docker-compose.yml` と起動手順を作る
- B: ステップ2 — CloudFormation / CDK の雛形を追加する
- C: ステップ3 — devcontainer を作る（Docker コンテナ内で開発）
- D: ステップ4 — TypeScript の presign 実装から始める

選択を受けたら、該当ステップのファイルをこのリポジトリに追加して、すぐに動作確認まで進めます。

---

このファイルは README から分離した技術的な補足・運用例・選択肢をまとめています。
