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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`EURLRTLG2S6U9`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-14T01:31:16.531000+00:00 2026/12/14/[$LATEST]f1da4ea4599343f5a6398f27f1c20673 Using model: us.amazon.nova-lite-v1:0
2026-12-14T01:31:18.245000+00:00 2026/12/14/[$LATEST]f1da4ea4599343f5a6398f27f1c20673 Switching to the shared Bedrock role (temporary, for lecture 7): arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock
2026-12-14T01:31:19.479000+00:00 2026/12/14/[$LATEST]f1da4ea4599343f5a6398f27f1c20673 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなお手伝いが必要ですか？質問や話したいことがありましたら、遠慮なくどうぞ。😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 28, "totalTokens": 30, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-14T01:31:19.492000+00:00 2026/12/14/[$LATEST]f1da4ea4599343f5a6398f27f1c20673 REPORT RequestId: d8e87700-3329-44b8-8bba-2814ffab0488	Duration: 4667.76 ms	Billed Duration: 5009 ms	Memory Size: 128 MB	Max Memory Used: 92 MB	Init Duration: 340.75 ms
```

- 気づき・疑問：自分のアカウントの Bedrock は `ThrottlingException`（Too many tokens per day）で使えず、Lambda は 1 回目の呼び出しで共有の Bedrock に切り替えた（ログの `Switching to the shared Bedrock role`）。そのため実行時間は約 4.7 秒と長く、うちコールドスタート（`Init Duration`）は約 0.34 秒だった。入力 2・出力 28 トークンと短い質問でも、自分のアカウントへの呼び出しが失敗するまでの待ちが加わるのが遅さの一因と考えられる。画面の URL はログインなしでも開けるが、API はトークンなしだと API Gateway が 401 を返し、Lambda は呼ばれない。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展2（基礎・実装・発展1・発展2-1・2-2 まで）
- やったこと：Codespaces ではなく、手元の WSL（Ubuntu）で行った。Terraform 1.17.2・AWS CLI v2・Node.js をユーザー領域に入れ、SSO でログインした。基礎（初回デプロイ、ログイン、401、ログの確認、月額試算）、実装（応答指示を加えて再デプロイし、戻した）、発展1（Gemini API に接続し、戻した）、発展2-1（エイリアスでカナリア → 切り替え → 切り戻し、CLI で直接戻したときのずれの確認）、発展2-2（AI に同じ流れを行わせ、3 か所で承認した）。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**：2026-12-14 01:31（UTC）に画面から「こんにちは」相当の短い質問を送り、回答が返った。ログの `Using model:` は `us.amazon.nova-lite-v1:0`。自分のアカウントの Bedrock は `ThrottlingException`（tokens per day）のため、共有の Bedrock に切り替えて回答した。`usage` は入力 2・出力 28 トークン、`stopReason` は `end_turn`。`REPORT` は Duration 4,667.76 ms（Billed 5,009 ms）、Init Duration 340.75 ms（コールドスタート）、メモリ 92 MB / 128 MB。
  - **公開範囲**：
    - 画面の URL（CloudFront）：誰でも開ける（ログインなしで HTTP 200）。ただし表示されるのはログイン画面で、URL は人に教えていない。S3 バケットは一般公開を禁止し、CloudFront（OAC）経由でだけ読める。
    - API（API Gateway の `/chat`）：Cognito のトークンが必要。トークンなしで呼ぶと API Gateway が `401` を返し、Lambda は呼ばれない。
    - サインアップ：できない（`AllowAdminCreateUserOnly = true`）。ログインできるのは `allowed_emails` に書いた 1 アドレスだけ。
    - ログインしないとできないこと：質問を送って回答を得ること（Bedrock を使うこと）。
  - **構成**（`terraform state list` から。data を除いて 36 リソース）：

    | 役割 | リソース |
    |---|---|
    | 画面の配信（CDN） | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
    | 画面ファイルの保存 | `aws_s3_bucket.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html`・`config_js`・`frontend[...]`（CSS・JS） |
    | 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
    | API の入口 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod`、CORS 用の `options`・`gateway_response` |
    | アプリの処理 | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic` |
    | 回答の生成（呼ぶ権限） | `aws_iam_role_policy.chat_lambda_bedrock`（`bedrock:InvokeModel`・`InvokeModelWithResponseStream`、共有ロールへの `sts:AssumeRole`） |
    | ログ | `aws_cloudwatch_log_group.chat_lambda` |

  - **月額試算**（無料利用枠を引く前。単価は AWS Price List API の us-east-1・オンデマンドの値。2026-12-14 に確認）：
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 = **月 20,000 回**。
    - 単価（Nova Lite）：入力 $0.00006 / 1K トークン、出力 $0.00024 / 1K トークン。
    - 試算 A（今回のログそのまま：入力 2・出力 28）：20,000 ×（2 × 0.00006 + 28 × 0.00024）/ 1,000 = **約 $0.14 / 月**。
    - 試算 B（会話を続ける想定：履歴を含めて入力 500・出力 300 トークン）：20,000 ×（500 × 0.00006 + 300 × 0.00024）/ 1,000 = 20,000 × $0.000102 = **約 $2.04 / 月**。会話を続けると履歴が毎回入力に入るので、入力トークンは回数に比例して増える。
    - 推論以外（参考）：Lambda は 128 MB × 5 秒 × 20,000 回 = 12,500 GB 秒 × $0.0000166667 ≒ $0.21 と、リクエスト $0.20 / 100 万件 ≒ $0.004。API Gateway（REST）は $3.50 / 100 万件 ≒ $0.07。CloudFront・S3・CloudWatch Logs・Cognito は、この利用量では小さいが、無料利用枠の条件は別に確かめる。
    - 合計の目安：試算 B で **月 $2.3 前後**。共有の Bedrock に切り替えている間は、推論の料金は運営のアカウントにかかる。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI（Claude Code）が行ったこと：ツールの導入、`terraform` と `aws` のコマンドの実行、plan の確認、`index.py`・`*.tf` の変更、ログの集計、単価の取得（AWS Price List API）、この `answer.md` の下書き。
  - 自分で行ったこと：SSO のログイン（ブラウザでの許可）、画面へのログイン（仮パスワードと新しいパスワードの設定）と画面からの質問、初回の apply の承認、2-2 の 3 か所の承認。
  - 自分で確かめていないこと：実装・発展1・発展2 の動作は、AI が `aws lambda invoke` で関数を直接呼んで確かめた。画面（API Gateway 経由）からは確かめていない。
- 気づき・疑問：
  - 「エラー 0 件」だけでは、品質の問題（回答が途中で切れる）を見逃す。カナリアの基準には、`stopReason` や回答の中身のような、内容の指標が要る。
  - エイリアスを使うと、切り戻しは Terraform で約 20 秒、CLI なら約 1 秒だった。ただし CLI ではコードと実物がずれるので、あとでどちらかにそろえる手順まで決めておく必要がある。
  - 応答指示（system）は、品質だけでなく出力トークン、つまり料金も大きく変える（1 回あたり約 1/9）。
  - 疑問：Gemini の `candidatesTokenCount`（554）が `maxOutputTokens`（512）を超えた理由。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`simplechat/lambda/index.py` の `request_payload` に応答指示（`system`）を 1 か所加えた。内容は「あなたは親切なアシスタントです。日本語で、3文以内で簡潔に答えてください。」。変更前に「AWS Lambda とは何ですか？」と聞くと、回答が長く、`maxTokens`（512）に達して途中で切れていた（`stopReason: max_tokens`）ため、短く完結した回答にしたかった。
  - 差分（`git diff`）：

    ```diff
             request_payload = {
    +            # 実装（第7回 宿題）：応答指示を加え、短く答えさせる
    +            "system": [{"text": "あなたは親切なアシスタントです。日本語で、3文以内で簡潔に答えてください。"}],
                 "messages": bedrock_messages,
    ```
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.`。`aws_lambda_function.chat` が update in-place で、変わる属性は `source_code_hash`（`"brxEawyS…" -> "emqarYCf…"`）と `last_modified` だけ。削除・置き換えはなし。
- 変更の前後の結果（同じ質問での違い）：同じ質問「AWS Lambda とは何ですか？」を、`aws lambda invoke` で関数に直接送って比べた（どちらも共有の Bedrock の Nova Lite）。

    | | 変更前（01:42 UTC） | 変更後（01:43 UTC） |
    |---|---|---|
    | 回答 | 見出し・箇条書きつきの長い説明。「使用例」の途中で切れた | 「AWS Lambdaは、サーバーレスコンピューティングサービスです。コードを実行する際のサーバー管理をAWSが行います。必要な分だけリソースを動的に割り当てます。」の 3 文 |
    | `stopReason` | `max_tokens`（途中で切れた） | `end_turn` |
    | 入力／出力トークン | 8 ／ 512 | 35 ／ 47 |
    | Lambda の Duration | 6,476.73 ms | 4,892.26 ms |

    応答指示のぶん入力は 27 トークン増えたが、出力が 512 → 47 に減ったので、1 回あたりの推論の料金は約 1/9 になった（Nova Lite の単価で $0.000123 → $0.0000134）。どちらもコールドスタートと共有の Bedrock への切り替えを含むので、時間の差は参考程度。
- 戻し方と、戻した結果：`git restore simplechat/lambda/index.py` で戻し、`terraform plan -out=day7.tfplan` で `source_code_hash` が元の値（`"emqarYCf…" -> "brxEawyS…"`）に戻るだけ（`Plan: 0 to add, 1 to change, 0 to destroy.`）なのを確かめてから apply した（`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`）。そのあとの `terraform plan` は `No changes.`。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：A の外部 LLM API。Gemini API（`generateContent`、v1beta）の `gemini-3.5-flash-lite`。無料枠のキー（第1回から使っている `GEMINI_API_KEY`）を使った。
- API の仕様（認証・リクエストとレスポンスの形）：
  - 接続：`POST https://generativelanguage.googleapis.com/v1beta/models/<モデル>:generateContent`（HTTPS）。
  - 認証：ヘッダー `x-goog-api-key: <キー>`（Bedrock は Lambda の実行ロール（IAM）で認証していた）。
  - 入力：`{"contents":[{"role":"user"|"model","parts":[{"text":...}]}], "generationConfig":{"maxOutputTokens":512,"temperature":0.7,"topP":0.9}}`。Bedrock の `messages`・`content`・`inferenceConfig.maxTokens` にあたる。
  - 出力：回答は `candidates[0].content.parts[*].text`、止まった理由は `candidates[0].finishReason`（`STOP`／`MAX_TOKENS`）、トークン数は `usageMetadata`（`promptTokenCount`・`candidatesTokenCount`）。
  - Codespaces ではなく手元の WSL から、最小の 1 リクエスト（「桃太郎の話を3行で教えて」）を `curl` で送り、HTTP 200・3 行の回答・`finishReason: STOP`・`promptTokenCount 9`／`candidatesTokenCount 78` を確かめてから、`index.py` に組み込んだ。
  - `index.py` の変更：`MODEL_ID` が `gemini` で始まるときだけ、標準ライブラリ `urllib.request` で Gemini を呼ぶ関数 `invoke_gemini` を使う。画面との会話履歴の役割は `assistant` のままにして、Gemini に送るときだけ `model` に変えた。タイムアウトは API Gateway の上限（29 秒）より短い 25 秒にした。HTTP エラーのときは、状態コードと本文（キーは含まれない）をログに書いて 500 を返す。
- API キーの渡し方：キーは Terraform を通さず、AWS CLI で Secrets Manager に `simplechat/gemini-api-key` として保存した（`aws secretsmanager create-secret --secret-string "$GEMINI_API_KEY"`。キーは画面に表示していない）。Terraform（`lambda.tf`）では、`data "aws_secretsmanager_secret"` で名前から ARN だけを読み、Lambda の実行ロールに、このシークレットだけを対象にした `secretsmanager:GetSecretValue`（`aws_iam_role_policy.chat_lambda_gemini_secret`）を付け、環境変数 `GEMINI_SECRET_ARN` で ARN を渡した。`index.py` は `get_secret_value` でキーを読み、グローバル変数に入れて使い回す。キーの値は state にもコードにも Git にも入っていない。
  - plan：`Plan: 1 to add, 1 to change, 0 to destroy.`（IAM ポリシーの追加、`aws_lambda_function.chat` の `source_code_hash`・環境変数 `MODEL_ID`（`us.amazon.nova-lite-v1:0` → `gemini-3.5-flash-lite`）・`GEMINI_SECRET_ARN` の更新）。apply は `Apply complete! Resources: 1 added, 1 changed, 0 destroyed.`
- 観測した失敗と、その原因・修正の根拠：組み込む前に、`curl` でわざと間違えた形を送って、どこで失敗するかを確かめた。
  - キーのヘッダーなし → `HTTP 403 PERMISSION_DENIED`（「Permission denied on the service.」）。認証の失敗。→ `x-goog-api-key` を付ける。
  - 存在しないモデル名（`gemini-9-nonexistent`）→ `HTTP 404 NOT_FOUND`（「models/… is not found for API version v1beta」）。接続先（パス）の失敗。→ モデル名を `gemini-3.5-flash-lite` にする。
  - 役割を `assistant` のまま送る → 予想（400）と違い、`HTTP 200` で通った。今の API は `assistant` も受け付けるようだが、仕様（ドキュメント）は `user`・`model` なので、コードでは `model` に変えて送った。
  - Lambda から「AWS Lambda とは何ですか？」と聞くと、回答が `finishReason: MAX_TOKENS`（`candidatesTokenCount 554`）で途中で切れた。Gemini は Nova より回答が長いので、`maxOutputTokens: 512` に達した。→ 生成量の上限か応答指示（実装で試した `system` にあたる `systemInstruction`）で調整できる。`maxOutputTokens` 512 に対して 554 と数えられたのは、トークンの数え方が上限の判定と違う（思考などが含まれる）ためと考えたが、確かめていない（疑問）。
- 動作の結果（Lambda のログなど）：`aws lambda invoke` で関数に直接送り、200 と回答を確かめた。会話の履歴（「私の名前はタロウです。」→「さっき私は何という名前だと言いましたか？」）にも「タロウ。」と答え、`assistant` → `model` の変換で履歴が伝わっていることを確かめた。

    ```text
    2026-12-14T01:46:14.906000+00:00 2026/12/14/[$LATEST]b489d993631a4c5dbc3ca2c39828d0ec Using model: gemini-3.5-flash-lite
    2026-12-14T01:46:19.506000+00:00 2026/12/14/[$LATEST]b489d993631a4c5dbc3ca2c39828d0ec Gemini response: {"finishReason": "MAX_TOKENS", "usageMetadata": {"promptTokenCount": 7, "candidatesTokenCount": 554, "totalTokenCount": 561, ...}, "modelVersion": "gemini-3.5-flash-lite"}
    2026-12-14T01:46:19.526000+00:00 2026/12/14/[$LATEST]b489d993631a4c5dbc3ca2c39828d0ec REPORT RequestId: 91042b11-14b4-4e39-a15e-a908f53d5847	Duration: 6309.51 ms	Billed Duration: 6647 ms	Memory Size: 128 MB	Max Memory Used: 92 MB	Init Duration: 337.02 ms
    ```
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：`git restore simplechat/lambda/index.py simplechat/terraform/lambda.tf` と、`terraform.tfvars` の `model_id` を `"us.amazon.nova-lite-v1:0"` に手で戻した。plan は `Plan: 0 to add, 1 to change, 1 to destroy.`（Secrets Manager の権限 `aws_iam_role_policy.chat_lambda_gemini_secret` の削除と、Lambda の `MODEL_ID` の戻し・`GEMINI_SECRET_ARN` の削除）で、apply は `Apply complete! Resources: 0 added, 1 changed, 1 destroyed.`。ログは `Using model: us.amazon.nova-lite-v1:0`（01:47:36 UTC）、その後の `terraform plan` は `No changes.`。シークレット本体は Terraform の管理外なので残っている（片付けで削除する）。

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：エイリアス `live` を 30 回呼び、版ごとに次の 3 つをすべて満たせば切り替え、1 つでも満たさなければ切り戻す。
  1. Green のエラー（ログの `Error` の行、500）が 0 件
  2. Green の応答時間（`REPORT` の `Duration`。コールドスタートの行を除いた中央値）が、Blue の 2 倍を超えない
  3. Green の回答が質問に沿っていて、途中で切れていない（`stopReason` が `end_turn`）
  - Green の呼び出しが 3 件未満なら、判断せずにもう 30 回呼ぶ。
- 2-1 Green の変更：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` → `us.amazon.nova-micro-v1:0` に変えた（1 か所だけ）。Blue はバージョン 1（Nova Lite）、Green はバージョン 2（Nova Micro）。
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
  - エイリアス化：`Plan: 3 to add, 3 to change, 2 to destroy.`（`aws_lambda_alias.live` の作成、`aws_api_gateway_integration.chat_post` の `uri` の付け替え、`aws_lambda_function.chat` の `publish = false -> true`、`aws_api_gateway_stage.prod` の更新、`aws_lambda_permission.api_gateway`（`qualifier = "live"` で forces replacement）と `aws_api_gateway_deployment.chatbot` の置き換え）。適用後のバージョンは `1`。
  - カナリア：`Plan: 0 to add, 2 to change, 0 to destroy.`（`aws_lambda_function.chat` の `MODEL_ID` と `version = "1" -> (known after apply)`、`aws_lambda_alias.live` に `routing_config` を追加）。適用後、エイリアスは `FunctionVersion: 1`、`AdditionalVersionWeights: {"2": 0.1}`。
  - 切り替え：`Plan: 0 to add, 1 to change, 0 to destroy.`（`aws_lambda_alias.live` の `function_version = "1" -> "2"`、`routing_config` の削除）。
  - 切り戻し：`Plan: 0 to add, 1 to change, 0 to destroy.`（`function_version = "2" -> "1"`）。
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：1 回目の 30 回は Blue 28・Green 2 で、基準により判断せずにもう 30 回呼んだ（Blue 26・Green 4）。合計 60 回で Blue 54・Green 6（約 10%）。ログ（`aws logs tail ... --since 10m`）をバージョン（ログストリーム名の `[1]`・`[2]`）ごとに集計した結果：

    | | Blue（バージョン 1） | Green（バージョン 2） |
    |---|---|---|
    | `Using model:` | `us.amazon.nova-lite-v1:0` | `us.amazon.nova-micro-v1:0` |
    | エラー | 0 | 0 |
    | `stopReason` | `Hello` はすべて `end_turn` | すべて `end_turn`（6 件） |
    | Duration の中央値（コールドスタートを除く） | 545.6 ms（54 件） | 470.5 ms（5 件） |
    | コールドスタート（Init Duration を含む行） | 7,357 ms（1 件） | 6,591 ms（1 件） |
    | 出力トークンの中央値 | 52 | 32.5 |
    | 回答の例 | 「Hello! How can I assist you today? ...」 | 「Hello! How can I assist you today? Whether you have questions, ...」 |

    - Blue の集計には、エイリアス化の直後に送った「AWS Lambda とは何ですか？」の 1 件（`max_tokens`）が入っている。`Hello` への回答はすべて `end_turn` だった。
- 2-1 切り替えたか、切り戻したか、その理由：**切り替えた**。Green は、エラー 0 件、応答時間の中央値が Blue の 0.86 倍（2 倍以内）、回答は質問に沿っていて `end_turn` で、3 つの基準をすべて満たした。切り替えたあとに 10 回呼ぶと、すべてバージョン 2 だった。そのあと、手順 6 の練習として切り戻した（10 回呼んで、すべてバージョン 1）。ただし Green の件数は 6 件と少なく、`Hello` という 1 種類の質問でしか比べていないので、日本語の長い質問での品質までは確かめていない。
- 2-1 切り戻しにかかった時間：`terraform.tfvars` の `stable_version` を `"1"` に戻してから、plan 10.9 秒＋apply 8.7 秒（`time` で `real 0m7.436s`）、合計約 **20 秒**。古いバージョン 1 が残っているので、作り直しは要らなかった。
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：`aws lambda update-alias --function-name simplechat-chat --name live --function-version 2` で、エイリアスを直接バージョン 2 に戻した（約 1 秒）。そのあとの `terraform plan` には、実物とコードのずれとして `function_version = "2" -> "1"`（`Plan: 0 to add, 1 to change, 0 to destroy.`）が出た。このままにすると、次に誰かが別の目的で apply したときに、緊急の変更が気づかれずに上書きされる。今回は CLI の変更が練習で、コード（`stable_version = "1"`）が決めた状態なので、**コードにそろえた**（plan で `"2" -> "1"` だけを確かめて apply し、そのあとの plan は `No changes.`）。本当の障害で CLI で戻した場合は、逆に `terraform.tfvars` をすぐに実物に合わせて書き換え、plan が `No changes.` になることを確かめるべきだと考える。
- 2-2 使った AI と、指示（貼り付け）：Claude Code（デスクトップアプリ、モデルは Claude Opus 5.5）。コマンドを実行する前に確認を求める設定は使わず（このセッションは自動で実行する設定だった）、その代わりに、AI が 3 か所で必ず止まって報告し、私が「承認」と書くまで先に進まないやり方にした。指示は「宿題を進めて」で、AI は problem.md の 2-2 のルールに従って次のように進めた。
  - Green の変更：`index.py` の `maxTokens` を 512 → 16（わざと回答が途中で切れる版）。`model_id` は 2-1 の Nova Micro から、Blue と同じ Nova Lite に戻した（Blue との違いを 1 か所にするため）。
  - 判断の基準：エラー 0 件、応答時間（コールドスタートを除く中央値）が Blue の 2 倍を超えない、回答が途中で切れない（`stopReason` が `max_tokens` でない）。
  - `apply` には、承認した plan のファイル（`green22.tfplan`・`rollback22.tfplan`）だけを渡し、`-auto-approve`・`destroy`・`state` のコマンドは使わない。報告にはアカウント ID・メールアドレスを書かない。
- 2-2 ① デプロイの報告と、自分の判断：AI の報告は「実行先のアカウントは `allowed_account_ids` と一致（ID は書かない）。`Plan: 0 to add, 2 to change, 0 to destroy.`。`aws_lambda_function.chat` の `source_code_hash`・`MODEL_ID`（micro → lite）の更新と新しいバージョン 3、`aws_lambda_alias.live` に `routing_config`（v3 に 10%）を追加。削除・置き換えはなし」。plan の件数と、削除・置き換えがないことを確かめて **承認** した。適用後のバージョンは `3`、エイリアスは `FunctionVersion: 1`、`AdditionalVersionWeights: {"3": 0.1}`。
- 2-2 ② カナリアの状況の報告と、自分の判断：AI は `Hello` を 60 回送り（Blue 55・Green 5）、次の表で報告し、**切り戻し** を提案した。理由は「エラー 0 件・応答時間は Blue の 0.68 倍で、2 つの基準は満たすが、Green は 5 件すべて `stopReason: max_tokens`（出力 16 トークン）で、文の途中で切れている。速いのは途中で止まっているからで、利用者に切れた回答が届く」。提案どおり **切り戻しを承認** した。

    | | Blue（v1） | Green（v3） |
    |---|---|---|
    | 回数 | 55 | 5 |
    | エラー | 0 | 0 |
    | `stopReason` | すべて `end_turn` | すべて `max_tokens` |
    | 出力トークンの中央値 | 52 | 16 |
    | Duration の中央値（コールドスタートを除く） | 545.9 ms | 373.1 ms |
- 2-2 ③ 切り替えの報告と、自分の判断：AI の報告は「`canary_weight = 0`（`stable_version = "1"` のまま）の plan。`Plan: 0 to add, 1 to change, 0 to destroy.`、`aws_lambda_alias.live` の `routing_config`（`"3" = 0.1`）を消すだけで、Lambda 本体は変わらない」。**承認** した。適用（`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`、`real 0m7.517s`）のあと、エイリアスは `FunctionVersion: 1`・`RoutingConfig: null`、30 回呼んですべてバージョン 1、`terraform plan` は `No changes.` で、完了とした。
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：
  - ルールに反した動きは見つからなかった。3 か所とも、AI は apply の前に止まって報告した。
  - ただし、このセッションは「実行前に確認を求めない」設定で動いていたため、ルールを守るかどうかは AI 任せだった。problem.md が求める「確認を求めるエージェント」の条件は満たしていない。コマンドそのものを毎回自分で読んで許可したわけではなく、報告と plan の要約・ファイルを読んで判断した。
  - 気をつけた点：AI は、エラーの数と応答時間だけでなく、ログの `stopReason` と回答の中身も比べていた。数だけを見ると Green は「速くてエラー 0」で、切り替えに見える。
  - AI の報告の不正確な点：② のログの集計は直近 6 分で取ったため、Blue には 2-1 の最後の呼び出しも混ざっていた（63 件）。回数は `ExecutedVersion` で数え直していて、AI 自身が報告で断っていた。
  - 完了後の後片付け：`git restore simplechat/lambda/index.py` で `maxTokens` を 512 に戻し、plan（`Plan: 0 to add, 1 to change, 0 to destroy.`、`source_code_hash` だけ）を確かめてから apply した。バージョン 4 ができたが、エイリアスは `stable_version = "1"` のまま（`RoutingConfig: null`）。そのあとの `terraform plan` は `No changes.`。
  - 2-1 との違い：2-1 は、私の代わりに AI が作業したあと結果を記録しただけで、途中で止めて判断する場面がなかった。2-2 は、各段階で止まり、判断の材料が表になってから決められたので、「何を見て決めたか」が記録に残った。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済（2026-12-14）。`terraform plan -destroy` で削除対象が 37 件（初回の 36 件＋発展2 の `aws_lambda_alias.live`）で、すべて simplechat のリソースであることを確かめてから削除した。発展1 のシークレット `simplechat/gemini-api-key` も `aws secretsmanager delete-secret --force-delete-without-recovery` で削除した。そのあと AWS CLI で、S3（simplechat）・CloudFront（ディストリビューション・OAC）・Lambda・API Gateway・Cognito・CloudWatch Logs（`/aws/lambda/simplechat`）・IAM ロール（simplechat）・Secrets Manager に何も残っていないことを確かめた。Codespaces は使っておらず、手元の WSL で作業したので、止めるものはない。
- `terraform destroy` の最後の行：`Apply complete! Resources: 0 added, 0 changed, 37 destroyed.`（`terraform plan -destroy -out=destroy.tfplan` で削除の計画を保存し、`terraform apply destroy.tfplan` で適用したため、`Destroy complete!` ではなくこの表示になった。plan の最後の行は `Plan: 0 to add, 0 to change, 37 to destroy.`）
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`（その前に `Versions: 51 件を削除しました。`、`DeleteMarkers: 36 件を削除しました。`）
