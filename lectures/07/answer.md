# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：website_bucket_name = "simplechat-web-3437a3d566dff61c9f8b45442a"
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```
resource "aws_lambda_function" "chat" {
    architectures                  = [
        "x86_64",
    ]
    arn                            = "arn:aws:lambda:us-east-1:343667911241:function:simplechat-chat"
    code_sha256                    = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
    code_signing_config_arn        = null
    description                    = null
    filename                       = "./.build/chat_lambda.zip"
    function_name                  = "simplechat-chat"
    handler                        = "index.lambda_handler"
    id                             = "simplechat-chat"
    image_uri                      = null
    invoke_arn                     = "arn:aws:apigateway:us-east-1:lambda:path/2015-03-31/functions/arn:aws:lambda:us-east-1:343667911241:function:simplechat-chat/invocations"
    kms_key_arn                    = null
    last_modified                  = "2026-12-13T00:04:18.693+0000"
    memory_size                    = 128
    package_type                   = "Zip"
    publish                        = false
    qualified_arn                  = "arn:aws:lambda:us-east-1:343667911241:function:simplechat-chat:$LATEST"
    qualified_invoke_arn           = "arn:aws:apigateway:us-east-1:lambda:path/2015-03-31/functions/arn:aws:lambda:us-east-1:343667911241:function:simplechat-chat:$LATEST/invocations"
    region                         = "us-east-1"
    reserved_concurrent_executions = -1
    response_streaming_invoke_arn  = "arn:aws:apigateway:us-east-1:lambda:path/2021-11-15/functions/arn:aws:lambda:us-east-1:343667911241:function:simplechat-chat/response-streaming-invocations"
    role                           = "arn:aws:iam::343667911241:role/simplechat-chat-lambda-role"
    runtime                        = "python3.14"
    signing_job_arn                = null
    signing_profile_version_arn    = null
    skip_destroy                   = false
    source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
    source_code_size               = 4171
    source_kms_key_arn             = null
    tags_all                       = {
        "Environment" = "Dev"
        "ManagedBy"   = "Terraform"
        "Project"     = "simplechat"
    }
    timeout                        = 30
    version                        = "$LATEST"

    environment {
        variables = {
            "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
            "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
        }
    }

    ephemeral_storage {
        size = 512
    }

    logging_config {
        application_log_level = null
        log_format            = "Text"
        log_group             = "/aws/lambda/simplechat-chat"
        system_log_level      = null
    }

    tracing_config {
        mode = "PassThrough"
    }
}

```

- STEP 4 の apply の最後の行：
website_bucket_name = "simplechat-web-3437a3d566dff61c9f8b45442a"
- STEP 4 の `cloudfront_distribution_id`：
cloudfront_distribution_id = "E20O1U6PAGCB9Y"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
```
2026-12-13T00:23:48.588000+00:00 2026/12/13/[$LATEST]2056b29255da404fb69c66059ac61b9b Using model: us.amazon.nova-lite-v1:0
2026-12-13T00:23:51.659000+00:00 2026/12/13/[$LATEST]2056b29255da404fb69c66059ac61b9b Bedrock response: {"output": {"message": {"content": [{"text": "LLMとは、大きく分けて以下の2つの意味があります。\n\n1. 英語の略語「Large Language Model」\n人工知能 (AI) の一種である言語モデルで、膨大なデータセットを使って学習され、自然言語を生成・理解・翻訳する能力を持つモデルを指します。OpenAIの「GPT」シリーズなどが代表的です。\n\n2. 法学の修士号「Master of Laws」\n法律の分野で高度な知識と専門性を身につけるための大学院レベルの学位です。法律実務家や学者が取得し、特定の法分野で深い理解と専門的なスキルを示す資格です。\n\n上記の2つの意味があり、文脈によってLLMの意味が異なるため、具体的な文脈や背景を知ることで正確な意味を理解することが重要です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 200, "totalTokens": 206, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T00:23:51.668000+00:00 2026/12/13/[$LATEST]2056b29255da404fb69c66059ac61b9b REPORT RequestId: 8bd95fbf-4f08-40bb-b60f-c30757e8ca3a    Duration: 4906.12 ms    Billed Duration: 5250 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 343.47 ms
```

- 気づき・疑問：
awsではなくazureやgcpではどんな挙動をするか気になっている。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎

- やったこと：

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
動作
2026-12-13T00:23:48.588000+00:00 2026/12/13/[$LATEST]2056b29255da404fb69c66059ac61b9b
Using model: us.amazon.nova-lite-v1:0
total token:206
Init Duration: 343.47 ms

公開範囲
画面の URLはURLを知っている人がアクセスキ可能
API・サインアップは登録したメールアドレス保有者に限定
ログインしないとチャットボットアプリが利用できない

構成
「演習で作るアプリ」の表の役割は、リソース"aws_s3_bucket.website"にあたる

月額試算
$967.2≒154,752(1USD=160円で計算)

算出式
推論の月額 = 質問数 ×（入力トークン数 × 入力単価 ＋ 出力トークン数 × 出力単価）で計算
質問数：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回
入力トークン数：6
入力単価：0.00006
出力トークン数：200
出力単価：0.00024


- AI ツールを使った箇所と、自分で確かめた範囲：
AIツールでは、演習の公開範囲を確認した。
自分で確かめたのは、動作やリソースなど。

- 気づき・疑問：
月額試算が想像以上に高額だったため、コスト管理は気を付けようと思った。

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
