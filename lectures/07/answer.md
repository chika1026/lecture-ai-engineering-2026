# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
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
      + source_code_hash               = "wLaoooYIl62rRhr3LpcUN2ME5TSAPDCbkJJ6kz9TmP8="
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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`EK0DI9OKQDRJJ`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/1.1 401 Unauthorized`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-12T15:16:41.928000+00:00 2026/12/12/[$LATEST]b2e20ba241124ffdb20f854eeb80b750 Using model: us.amazon.nova-lite-v1:0
2026-12-12T15:16:43.485000+00:00 2026/12/12/[$LATEST]b2e20ba241124ffdb20f854eeb80b750 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！明日の天気については、お住まいの地域によって大きく異なる可能性があります。天気予報は、お住まいの地域の気象情報ウェブサイトやアプリ、またはお使いのデバイスの天気ウィジェットで最新の情報を確認することをお勧めします。\n\n例えば、日本の場合、NHKの天気予報、Yahoo!天気、Weathernews、または気象庁のウェブサイトなどが信頼できる情報源です。\n\n具体的な地域や日付を教えていただければ、より詳細な情報を提供できるかもしれません。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 117, "totalTokens": 124, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-12T15:16:43.489000+00:00 2026/12/12/[$LATEST]b2e20ba241124ffdb20f854eeb80b750 REPORT RequestId: 7b9d22bf-7180-40ea-9572-9f55f8bd85c6	Duration: 3625.16 ms	Billed Duration: 4028 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 402.01 ms
```

- 気づき・疑問：
  - `terraform plan` で適用前に「36 追加・0 変更・0 削除」と Lambda の IAM 権限（`bedrock:InvokeModel` 等と共有ロールの `sts:AssumeRole` のみ）を確認できるため、意図しない削除や過剰権限を防げる。
  - ログイン前に API エンドポイントを呼ぶと API Gateway の Cognito Authorizer が `401 Unauthorized` を返し、Lambda 自体は起動されない（ログにも出ない）ため、認証とアプリ処理の境界が明確に分かれていることが確かめられた。
  - state をローカルではなく S3 バケット（暗号化・バージョニング・ロックファイル付き）に保存することで、環境を作り直しても構成管理と片付けを継続できる設計が実務的だと感じた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：AWS SSO ログイン、state 用 S3 バケット作成、React 画面ビルド、`terraform plan` 確認、`terraform apply` による 36 リソースの初回デプロイ、未認証 API の 401 確認、公開 URL での初回ログイン・パスワード変更・チャット質問、CloudWatch Logs 確認、`terraform state list` による構成確認、月額試算を実施した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**：
    - 実行時刻：1回目 `2026-12-12T15:16:41Z`（JST 2026-12-13 00:16:41）、2回目（会話継続）`2026-12-12T15:17:10Z`（JST 00:17:10）
    - 使用モデル：`us.amazon.nova-lite-v1:0`（自分の AWS アカウントの Bedrock で直接応答し、共有ロールへの切替は不要だった）
    - トークン数：1回目 `inputTokens: 7` / `outputTokens: 117`（合計 124）、2回目 `inputTokens: 139` / `outputTokens: 223`（合計 362。会話履歴が入力に含まれるため入力が増加）
    - 実行時間・メモリ：1回目（コールドスタート）`Duration: 3625.16 ms`（`Init Duration: 402.01 ms` / `Billed Duration: 4028 ms` / `Max Memory Used: 90 MB` / `128 MB`）、2回目（ウォーム）`Duration: 1660.53 ms`（`Billed Duration: 1661 ms` / `Max Memory Used: 90 MB`）
  - **公開範囲**：
    - CloudFront の公開 URL へはインターネットからアクセスできるが、画面にサインアップ（Create Account）機能はなく、`terraform.tfvars` の `allowed_emails` に登録したユーザーのみ仮パスワードでログイン可能。
    - 未ログインで API Gateway の `/chat` を呼ぶと Cognito Authorizer が `HTTP/1.1 401 Unauthorized` で拒否し、Lambda は実行されない。画面保存用の S3 バケットもパブリックアクセスブロックと CloudFront OAC により直接公開を禁止している。
  - **構成**（`terraform state list` 全 44 件のうち実リソース 36 件と「演習で作るアプリ」の対応）：
    - 画面の配信（CDN）：`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`
    - 画面ファイルの保存：`aws_s3_bucket.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend["assets/index-CcxwEGk7.css"]`、`aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]`
    - 利用者の認証：`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`
    - API の入口：`aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_method.options["chat"]`/`["root"]`、`aws_api_gateway_integration.options["chat"]`/`["root"]`、`aws_api_gateway_method_response.options["chat"]`/`["root"]`、`aws_api_gateway_integration_response.options["chat"]`/`["root"]`、`aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]`/`["DEFAULT_5XX"]`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod`
    - アプリの処理：`aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic`
    - 回答の生成（Bedrock 権限）：`aws_iam_role_policy.chat_lambda_bedrock`
    - ログ：`aws_cloudwatch_log_group.chat_lambda`
    - （このほか `data.*` 8 件を参照し、state 自体は別途作成した S3 バケットに保存）
  - **月額試算**（無料利用枠を差し引く前の推論費用）：
    - 仮定：利用者 100 人 × 1 日 10 回 × 20 日 ＝ **20,000 回 / 月**
    - 単価（`us-east-1` オンデマンド、Amazon Nova Lite / AWS Bedrock 料金ページ）：入力 `$0.06` / 100万トークン、出力 `$0.24` / 100万トークン
    - 計算（1回目実績 入力 7 / 出力 117 tokens 基準）：`20,000 × (7 × 0.06 / 1,000,000 + 117 × 0.24 / 1,000,000)` ＝ **`$0.5700 USD / 月`**
    - 参考（2回目実績 入力 139 / 出力 223 tokens 基準）：`20,000 × (139 × 0.06 / 1,000,000 + 223 × 0.24 / 1,000,000)` ＝ **`$1.2372 USD / 月`**（2回平均の入力 73 / 出力 170 tokens 基準では `$0.9036 USD / 月`）
    - 補足：会話が続くほど履歴が入力に含まれるため単価は上がる。また上記は推論費用のみであり、Lambda・API Gateway・CloudFront・S3・CloudWatch Logs・Cognito にも利用量に応じた課金が別途発生する（無料利用枠の条件は別途確認が必要）。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツールを使った箇所：ローカルへの AWS CLI / Terraform / Node.js 導入、React 画面ビルド、state 用 S3 バケット作成および Terraform / AWS CLI コマンドの実行補助、Lambda ログからの月額試算と `answer.md` 下書き作成。
  - 自分で確かめた範囲：AWS SSO ログインのブラウザ承認、`terraform plan`（36 追加・0 変更・0 削除と IAM 権限）の確認と `apply` 実行の承認、招待メールの仮パスワードを使った公開 URL へのログイン・パスワード変更・チャット質問と回答の目視確認、`answer.md` に秘密情報が含まれていないことの確認。
- 気づき・疑問：
  - 1回あたりのトークン数が小さければ月 20,000 回の推論費用でも 1 USD 前後だが、会話履歴が長くなると入力トークンが比例して増えるため、履歴の保持件数や上限設計が重要だと分かった。
  - コールドスタート時（`Init Duration: 402.01 ms`）とウォーム時（`1660.53 ms`）の差も実測でき、サーバーレス構成の振る舞いを具体的に理解できた。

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

- 片付けの状況：済
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
