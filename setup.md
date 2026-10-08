# AWSバックアップ一覧の自動取得の設定

## Google Cloud（GCP）の設定

rcloneがGoogle Drive APIを使うために、OAuthクライアントIDが必要です。  
rcloneの共用のクライアントIDは2026年中に廃止されるため、専用のクライアントIDを作成します。  
費用はかかりません（請求先アカウントの登録は不要です）。

1. [Google Cloud Console](https://console.cloud.google.com/) で新しいプロジェクトを作成します。
   - プロジェクト名：`se-assistant-s3-backup-check`
2. 「APIとサービス」→「ライブラリ」で「Google Drive API」を有効にします。
3. 「OAuth同意画面」を設定します。
   - 対象：内部
4. 「データアクセス」で、スコープ `.../auth/drive.file` を追加します。
5. 「クライアント」で、種類「デスクトップアプリ」のクライアントを作成し、クライアントIDとクライアントシークレットを控えます。
   - クライアントIDとクライアントシークレットは、1Password > ISR > 日次処理awsバックアップ確認 に保存しています。

## rcloneの設定（Mac）

1. rcloneをインストールします。  
   `brew install rclone`
2. `rclone config` で、下記の内容でリモートを作成します。
   - name：`gdrive`
   - Storage：`drive`
   - client_id / client_secret：GCPで作成した値（1Password > ISR > 日次処理awsバックアップ確認）
   - scope：`drive.file`
   - Shared Drive：No（マイドライブを使用）
   - ブラウザが開くので、GCPのプロジェクトと同じ組織のアカウントでログインして許可します。
3. 設定ファイルの権限を変更します。  
   `chmod 600 ~/.config/rclone/rclone.conf`
4. 接続を確認します。  
   `rclone lsd gdrive:`

## シェルスクリプトとcronの設定（Mac）

シェルスクリプトの内容は、1Password > ISR > 日次処理awsバックアップ確認 の `dailyAws.sh` を参照してください。

- cronのPATHは最小限のため、`aws`、`rclone` はフルパスで記載します。
- `crontab -e` で下記を設定します。  
  `40 6 * * * /Users/xxx/dailyAws.sh`
- エラーはcronのローカルメール（`/var/mail/ユーザー名`）に送られます。
- Macがスリープしている時間帯は実行されません。cronの実行前にスリープを解除するよう、下記を設定します。  
  `sudo pmset repeat wakeorpoweron MTWRFSU 06:35:00`
  - `pmset repeat` は既存の繰り返し設定を置き換えます。他の繰り返し設定がある場合は、同じコマンドで併せて指定してください。
    例：毎日18時にスリープする設定も併せて行う場合  
    `sudo pmset repeat wakeorpoweron MTWRFSU 06:35:00 sleep MTWRFSU 18:00:00`
  - 設定は `pmset -g sched` で確認できます。

## GASの設定

1. `initScriptProperties` を実行し、スクリプトプロパティ `AWS_LOG_FOLDER_ID` を作成します。
2. スクリプトプロパティ `AWS_LOG_FOLDER_ID` に、`S3BackupDaily` フォルダのIDを設定します。
3. トリガーを設定します。
   - 実行する関数：`setAwsLogByTrigger`
   - イベントのソース：時間主導型
   - タイプ：日付ベースのタイマー
   - 時刻：午前7時〜8時
4. `S3BackupDaily` フォルダを、スプレッドシートを使用する担当者と共有します。

## clasp pushの注意

clasp 3.x では、`.clasp.json` の `fileExtension` は `.gs` のみを対象とする設定として扱われ、`src/setLogs.js` がpushされません。  
`.clasp.json` には `"scriptExtensions": [".js", ".gs"]` を指定してください。
