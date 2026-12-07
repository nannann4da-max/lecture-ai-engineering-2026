# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
  Plan: 36 to add, 0 to change, 0 to destroy.

- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック：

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

- STEP 4 の apply の最後の行：
  Apply complete! Resources: 36 added, 0 changed, 0 destroyed.

- STEP 4 の `cloudfront_distribution_id`：
  E2J9Q57NFLYZ7J

- STEP 5 のログイン前の API の結果（`curl` の1行目）：
  HTTP/2 401

- STEP 5 の Lambda のログ：

```text
2026-12-07T07:16:00.902000+00:00 2026/12/07/[$LATEST]b892429783d34c2bbe2f8ec787bbe53e Using model: us.amazon.nova-lite-v1:0
2026-12-07T07:16:01.989000+00:00 2026/12/07/[$LATEST]b892429783d34c2bbe2f8ec787bbe53e Bedrock response: {"output": {"message": {"content": [{"text": "海洋生分解性プラスチックとは、海洋環境で微生物によって分解される能力を持つプラスチックのことです。従来のプラスチックは環境中で長期間分解されずに蓄積しますが、生分解性プラスチックは特定の条件下で微生物により分解され、最終的には二酸化炭素や水に戻ります。この技術は海洋汚染の緩和に貢献し、持続可能な環境保護の一助となると期待されています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 20, "outputTokens": 116, "totalTokens": 136, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T07:16:02.002000+00:00 2026/12/07/[$LATEST]b892429783d34c2bbe2f8ec787bbe53e REPORT RequestId: 83181f42-5a06-4fe4-9f90-f8beb369ccac Duration: 2862.88 ms Billed Duration: 3192 ms Memory Size: 128 MB Max Memory Used: 90 MB Init Duration: 328.52 ms
```

- 気づき・疑問：
  Terraformを利用することで、複数のAWSサービスをまとめて構築できることが分かった。また、applyの前にplanを確認することで、意図しないリソースの作成や削除を防ぐことができると理解した。
  AWSへのログインと、CodespacesからAWSを操作するための認証設定が別であることも学んだ。

## 宿題

- どこまで進んだか：基礎

- やったこと：
  Terraformを用いてAWS上にチャットアプリを構築し、Amazon Bedrockを利用した回答生成、認証機能、Lambdaのログを確認した。

- 基礎の記録：

### 動作

質問：
「海洋生分解性プラスチックとは何か、3行で説明してください。」

ログイン後に質問を送信し、正常に回答が返ることを確認した。

| 項目 | 結果 |
|---|---|
| 実行日時（JST） | 2026/12/07 16:16 |
| モデル | us.amazon.nova-lite-v1:0 |
| 入力トークン数 | 20 |
| 出力トークン数 | 116 |
| 合計トークン数 | 136 |
| 実行時間 | 2862.88 ms |
| 課金対象時間 | 3192 ms |
| 最大メモリ使用量 | 90 MB |
| 割り当てメモリ | 128 MB |
| 終了理由 | end_turn |

### 公開範囲

画面のURLにはインターネットからアクセスできるが、チャット機能を利用するにはCognitoによる認証が必要である。

ログインしていない状態でAPIにPOSTリクエストを送信したところ、HTTP/2 401が返り、アクセスが拒否されることを確認した。

設定上、ログインできるのはallowed_emailsに登録された利用者のみであり、任意の利用者がサインアップすることはできない。

### 構成

planおよびapplyの結果と教材を基に、各サービスの役割を整理した。

| 役割 | AWSサービス |
|---|---|
| Web画面の配信 | Amazon CloudFront |
| Web画面のファイル保存 | Amazon S3 |
| 利用者の認証 | Amazon Cognito |
| APIの入口 | Amazon API Gateway |
| アプリの処理 | AWS Lambda |
| AIによる回答生成 | Amazon Bedrock |
| ログの記録 | Amazon CloudWatch Logs |
| 権限の管理 | AWS IAM |
| Terraform stateの保存 | Amazon S3 |

### 月額試算

以下の利用条件を仮定した。

- 利用者数：100人
- 1人あたりの質問数：10回/日
- 月間利用日数：20日
- 月間質問数：100 × 10 × 20 = 20,000回
- 1回あたりの入力：20トークン（実測値）
- 1回あたりの出力：116トークン（実測値）

Amazon Nova Liteのオンデマンド利用単価：

- 入力：0.06 USD / 1,000,000 tokens
- 出力：0.24 USD / 1,000,000 tokens

入力料金：
20,000 × 20 × 0.06 / 1,000,000 = 0.024 USD

出力料金：
20,000 × 116 × 0.24 / 1,000,000 = 0.5568 USD

合計：
0.024 + 0.5568 = 0.5808 USD/月

1ドル150円と仮定すると、約87.12円/月となる。

この試算は無料利用枠を適用する前のAI推論料金のみであり、Lambda、API Gateway、S3、CloudFront、CloudWatch Logsなどの利用料金は含まない。

また、会話履歴や質問・回答の長さによりトークン数が増加した場合は、料金も増加する。

参考：
https://aws.amazon.com/bedrock/pricing/

- AI ツールを使った箇所と、自分で確かめた範囲：
  ChatGPTを使用して、AWS認証の手順、Terraformの操作方法、planの確認項目、ログの読み方、月額費用の計算および解答の整理について支援を受けた。
  コマンドの実行、AWSへのログイン、planの出力、デプロイ、チャットアプリへのログイン、回答生成、未認証アクセスの拒否、ログの取得については自分の環境で確認した。

- 気づき・疑問：
  AIアプリを公開するためには、AIモデルだけでなく、認証やWeb画面の配信、API、ログ管理などの複数の仕組みが必要であることが分かった。
  また、Codespacesを停止してもAWS上のリソースは残るため、利用料金の管理や不要なリソースの削除が重要であると理解した。

### 実装 の記録

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果：

### 発展2 の記録

- 2-1 判断の基準：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行：
- 2-1 カナリアの結果：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：


## 片付け

- 片付けの状況：済
- `terraform destroy` の最後の行：
  Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除：
  バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。

AWSマネジメントコンソールにて、S3、CloudFront、Lambda、API Gateway、Cognito、CloudWatchの残存リソースが0件であることを確認した。
