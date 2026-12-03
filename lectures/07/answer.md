# 第7回 解答

## 演習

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
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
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
- STEP 4 の `cloudfront_distribution_id`：`E1KIR16T2QH1KY`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-03T08:53:07.750000+00:00 2026/12/03/[$LATEST]281323600939422aae1d261642f4c213 Using model: us.amazon.nova-lite-v1:0
2026-12-03T08:53:09.402000+00:00 2026/12/03/[$LATEST]281323600939422aae1d261642f4c213 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！私の名前はOpen Assistantです。私はオープンソースの人工知能アシスタントで、オープンな情報や知識の提供、人々とのコミュニケーションを支援するために開発されました。\n\n私は自然言語処理技術を使用して、テキストベースの質問や会話に応答することができます。様々な分野の知識を持っていますが、常に学習を続け、より正確で最新の情報を提供するよう努めています。\n\n質問やお話しすることがあれば、お気軽にどうぞ！できる限りお手伝いさせていただきます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 121, "totalTokens": 127, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-03T08:53:09.411000+00:00 2026/12/03/[$LATEST]281323600939422aae1d261642f4c213 REPORT RequestId: 922fe4e0-408e-448f-8cd2-84ae051ac66b    Duration: 3548.13 ms    Billed Duration: 3914 ms  Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 365.38 ms
```

- 気づき・疑問：
  - `terraform plan` の段階で作成される全 36 リソースや IAM 権限を事前に確認でき、CloudFront の OAC による S3 非公開化や API Gateway の Cognito Authorizer による認証制御がコード（IaC）として宣言的に管理されている点が理解できた。
  - 共有ロールに切り替わることなく自分の AWS アカウント上で直接 Amazon Nova Lite を呼び出せた。また、コールドスタート時（`Init Duration: 365.38 ms`）の初期化オーバーヘッドや、トークン消費量の内訳を CloudWatch Logs で具体的に確認できた。

## 宿題

- どこまで進んだか：基礎
- やったこと：
  - `lec07` ブランチ作成・Codespaces 環境更新後、AWS SSO でログインして対象アカウントとロールを確認した。
  - S3 バックエンド用バケットを作成し、React フロントエンドをビルドしたうえで `terraform.tfvars` にアカウント ID と許可メールアドレスを設定し、`terraform plan`・`apply` により全 36 リソースをデプロイした。
  - 公開 URL での初回ログイン（仮パスワード変更）およびチャット応答、未認証 `curl` リクエストでの `401` 拒否、CloudWatch Logs の出力を確認し、`terraform state list` による構成整理と月額利用料の試算を行った。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：
    - 実行時刻（UTC）：`2026-12-03T08:53:07` 〜 `08:53:09`
    - 使用モデル：`us.amazon.nova-lite-v1:0`（共有ロールへの切り替えなし）
    - トークン数：入力 `6` トークン、出力 `121` トークン（合計 `127` トークン）
    - 実行時間：Lambda 実行時間 `3548.13 ms`（課金時間 `3914 ms`、コールドスタート初期化 `365.38 ms`、最大使用メモリ `90 MB` / `128 MB`）
  - 公開範囲：
    - 画面の URL（CloudFront）：URL を知る人はアクセス可能だが、画面ファイル（HTML/JS/CSS）の配信のみであり、S3 バケット自体はパブリックアクセスブロックと OAC（Origin Access Control）により直接アクセス不可。
    - サインアップ：Cognito User Pool で `allow_admin_create_user_only = true` に設定されており、利用者の自己サインアップは不可。事前に `allowed_emails` に登録した管理者作成ユーザーのみ利用できる。
    - API（API Gateway `/prod/chat`）：POST メソッドに `COGNITO_USER_POOLS` オーソライザーが設定されており、ログインして有効な認証トークン（JWT）を取得したユーザーのみ呼び出し可能。未ログイン状態では画面からのチャット送信や API の直接呼び出しはできず `401 Unauthorized` で拒否される。
  - 構成（`terraform state list` より、役割ごとの主な AWS リソース）：
    - 画面の配信（CDN）：`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`
    - 画面ファイルの保存：`aws_s3_bucket.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend["..."]`
    - 利用者の認証：`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`
    - API の入口：`aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`（および `options`）、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod`、`aws_api_gateway_gateway_response.cors["..."]`
    - アプリの処理・権限：`aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy.chat_lambda_bedrock`、`aws_iam_role_policy_attachment.chat_lambda_basic`
    - ログ：`aws_cloudwatch_log_group.chat_lambda`
    - （上記 Terraform 管理の 36 リソースに加え、Terraform の state 保存用 S3 バケット `simplechat-tfstate-<ACCOUNT_ID>-us-east-1` を事前スクリプトで作成）
  - 月額試算（Amazon Bedrock 推論費用）：
    - 前提：利用者 `100` 人 × 1 日 `10` 回 × 月 `20` 日 = 月間 `20,000` 回の質問を仮定。1 回あたりのトークン数は実測ログと同じ入力 `6` トークン・出力 `121` トークンとする（会話履歴の蓄積は含まない最小ケース）。
    - モデル単価（Amazon Bedrock 料金ページ、米国東部・バージニア北部 `us-east-1` の `Amazon Nova Lite` オンデマンド料金）：入力 `$0.00006` / 1,000 トークン（`$0.06` / 100万トークン）、出力 `$0.00024` / 1,000 トークン（`$0.24` / 100万トークン）。
    - 1 回あたりの推論単価：`6 × ($0.00006 / 1,000) + 121 × ($0.00024 / 1,000) = $0.00000036 + $0.00002904 = $0.0000294`
    - 推論の月額：`20,000 回 × $0.0000294 = $0.588`（1 ドル = 150 円換算で約 88 円）
    - 補足：実運用では会話履歴が入力トークンに累積するため入力費用がさらに増加し、これに加えて Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の利用料（無料利用枠超過分）が別途かかる。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツールを使った箇所：`answer.md` の記述の整理、Amazon Nova Lite の料金単価調査および月額試算の検算補助。
  - 自分で確かめた範囲：Codespaces 環境構築、AWS SSO ログインと実行先アカウントの確認、`terraform plan` / `apply` によるデプロイ、公開 URL での初回パスワード変更とチャット動作、`curl` による未認証アクセスの `401` 応答、CloudWatch Logs の実測値、`terraform state list` の構成、および後述の「片付け」による全リソース削除。
- 気づき・疑問：
  - 推論単価が非常に安価な Amazon Nova Lite を使えば、月 2 万回規模の短いやり取りでも Bedrock 推論自体のコストは 1 ドル未満に収まる一方、長い会話履歴を毎回コンテキストとして送る設計では入力トークン数が増えるため、履歴の圧縮や制限がコスト管理上、重要になると分かった。

## 片付け

- 片付けの状況：済
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`