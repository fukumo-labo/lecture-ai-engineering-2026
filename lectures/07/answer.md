# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E2YF2NP162ENUT
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T00:57:11.602000+00:00 2026/12/06/[$LATEST]c1a0b5fdeeda40509c4e34e714a735db Using model: us.amazon.nova-lite-v1:0
2026-12-06T00:57:12.432000+00:00 2026/12/06/[$LATEST]c1a0b5fdeeda40509c4e34e714a735db Bedrock response: {"output": {"message": {"content": [{"text": "AWS Lambdaは、イベントによって自動的に実行されるサーバーレスコンピューティングサービスです。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 10, "outputTokens": 23, "totalTokens": 33, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T00:57:12.443000+00:00 2026/12/06/[$LATEST]c1a0b5fdeeda40509c4e34e714a735db REPORT RequestId: 676fa194-88b4-4616-bff6-0259912b0595	Duration: 2765.35 ms	Billed Duration: 3141 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 375.63 ms
```

- 気づき・疑問：
  - 実行環境は手元の Mac（Codespaces ではない）。Terraform v1.17.3、AWS CLI 2.33.6
  - 自分のアカウントの Bedrock がそのまま使えた（ログに `Switching to the shared Bedrock role` は出ていない）
  - plan で、Lambda の権限が `bedrock:InvokeModel`・`bedrock:InvokeModelWithResponseStream` と、共有ロールへの `sts:AssumeRole` だけであることを確かめてから apply した
  - Lambda の初回はコールドスタート（Init Duration 約 0.38 秒）があり、実行時間 2.77 秒のうち大半は Bedrock の応答待ちだった

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習の STEP 1〜5 を行い、初回デプロイを完了した。画面からログインして「AWSのLambdaとは何ですか？一言で」と質問し、回答を確かめた。ログイン前の API が 401 になることを `curl` で確かめた
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**：2026-12-06 00:57 UTC（09:57 JST）に 1 回質問。モデルは `us.amazon.nova-lite-v1:0`。usage は入力 10 / 出力 23 トークン（合計 33）。Lambda の実行時間 2,765 ms（課金 3,141 ms）、メモリ 128 MB 中 90 MB 使用、初期化 376 ms
  - **公開範囲**：
    - 画面の URL（CloudFront）：URL を知っていれば誰でも開ける（HTTP 200）。ただし画面だけで、ログインしないとチャットは使えない
    - API（API Gateway）：URL は公開されているが、Cognito のトークンがないと 401 で拒否される。Lambda も呼ばれない
    - サインアップ：画面に Create Account がなく、`allowed_emails` に書いた 1 アドレスだけが管理者作成のユーザーとしてログインできる
    - 画面ファイルの S3 バケットは一般公開を禁止しており、CloudFront（Origin Access Control）からだけ読める
  - **構成**（`terraform state list` より。リソース 36 個）：

| 役割 | リソース |
|---|---|
| 画面の配信（CDN） | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
| 画面ファイルの保存 | `aws_s3_bucket.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html`・`config_js`・`frontend[...]`（2 個） |
| 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
| API の入口 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_stage.prod`、`aws_api_gateway_deployment.chatbot`、resource・method・integration・CORS 応答など 11 個 |
| アプリの処理 | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic` |
| 回答の生成（Bedrock の権限） | `aws_iam_role_policy.chat_lambda_bedrock`（モデル ID は Lambda の環境変数 `MODEL_ID`） |
| ログ | `aws_cloudwatch_log_group.chat_lambda` |

  - **月額試算**（推論のみ）：
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回／月
    - 単価（`us-east-1`、Amazon Nova Lite、オンデマンド。AWS Pricing API で確認）：入力 $0.00006 / 1K トークン、出力 $0.00024 / 1K トークン
    - ① 今回のログの usage（入力 10 / 出力 23）のまま：20,000 ×（10 × 0.00006 + 23 × 0.00024）/ 1,000 = 約 $0.12／月
    - ② 会話を続けて履歴が入力に入る場合の仮定（入力 500 / 出力 300）：20,000 ×（500 × 0.00006 + 300 × 0.00024）/ 1,000 = 約 $2.04／月
    - 今回の質問は 1 往復だけで、システムプロンプトも短いため入力が 10 トークンと小さい。実際の利用では会話の履歴で入力が増えるので、②のほうが現実に近いと考える
    - Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は含めていない（無料利用枠の条件も未確認）
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツールに任せた箇所：不明な事項の確認、試算のやり方の確認
- 気づき・疑問：
  - 保存した plan（`day7.tfplan`）を apply に渡すので、読んだ内容と違うものが適用されない、という流れが安心できた
  - 画面の URL 自体は誰でも開けるので、「URL を教えない」ことと「ログインがないと API が使えない」ことの 2 段で守っていると分かった
  - 推論の費用は 1 回の質問の usage だけでは小さく出るので、会話の長さの仮定で大きく変わる

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：完了（2026-12-06。`terraform plan -destroy` で `Plan: 0 to add, 0 to change, 36 to destroy.` を確かめてから実行）
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
  - 手元の Mac（macOS の bash）では、`delete-state-bucket.sh` が state の確認までは進んだものの、版を消す `aws s3api list-object-versions --query "{Objects: ...}"` の部分で引用符が崩れて `Bad value for --query` になり、何も消さずに止まった。同じ手順（全ての版 9 件と削除マーカー 4 件を消してからバケットを削除し、`backend.hcl` を消す）を、`--query` を一重引用符の変数に入れて手で実行した
  - 削除後に CLI で確認：`simplechat` で始まる S3 バケット・Lambda・CloudWatch Logs のロググループ、CloudFront、API Gateway、Cognito のユーザープール、Secrets Manager のシークレットは、どれも 0 件
