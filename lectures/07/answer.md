# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：
  Plan: 36 to add, 0 to change, 0 to destroy.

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


- STEP 4 の apply の最後の行：
  Codespacesの再起動により完了行を取得できなかった。
  再起動後、保存済みplanの適用時にSaved plan is staleが発生した。
  terraform state listで管理対象リソース36件が登録済みであることを確認し、その後の動作確認にも成功した。

- STEP 4 の `cloudfront_distribution_id`：
  E20U3DQT1CFF62

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
  HTTP/2 401

- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T04:33:37.209000+00:00 2026/12/07/[$LATEST]afb76cf3998242f78de4fb6339bccd53 Using model: us.amazon.nova-lite-v1:0
2026-12-07T04:33:38.626000+00:00 2026/12/07/[$LATEST]afb76cf3998242f78de4fb6339bccd53 Bedrock response: {"output": {"message": {"content": [{"text": "桃太郎は、おじいさんとおばあさんから生まれた桃で、幼い頃におじいさんとおばあさんが見つけました。成長すると、おじいさんとおばあさんが鬼退治に向かうよう言われ、悪鬼を退治するために旅に出ました。仲間たちと共に、鬼ヶ島に乗り込み、悪鬼たちを退治し、宝を持ち帰りました。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 12, "outputTokens": 94, "totalTokens": 106, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T04:33:38.630000+00:00 2026/12/07/[$LATEST]afb76cf3998242f78de4fb6339bccd53 REPORT RequestId: 2cebfdba-9fa0-4812-a3dd-84a7f35bbbcf       Duration: 3328.11 ms    Billed Duration: 3695 ms   Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 365.99 ms
```

- 気づき・疑問：

  Terraformによって、Web配信・ユーザー認証・API・AIモデルへの接続を一括して構築できることを確認した。

  Codespacesの再起動後に保存済みplanが適用できなくなったが、stateを確認することで構築状況を把握できた。作業環境の状態とAWS上のリソースの状態を分けて考える必要があると分かった。

  Cognitoの招待メールが迷惑メールに分類されていたため、当初はログインできなかった。

  AIチャットの動作自体は正常だったが、桃太郎の出生について事実誤認が含まれていた。システムの動作確認と生成AIの回答品質の評価は別々に行う必要がある。

  また、CloudWatchにはAIの回答本文も記録されるため、実運用ではログに含まれる個人情報や機密情報の取り扱いにも注意が必要だと感じた。

  IAMポリシーではBedrockの呼び出し対象がResource "*"になっていた。本番運用では最小権限の観点から、対象モデルを限定することも検討したい。

## 宿題

## 宿題

- どこまで進んだか：基礎
- やったこと：
  AWS上にAIチャットを構築し、ログイン、AI応答、
  未認証アクセスの拒否、実行ログの確認を行った。

- 基礎の記録（動作・公開範囲・構成・月額試算）：

  **動作確認**
  - 実行日時：2026-12-07 13:33 JST
  - モデル：us.amazon.nova-lite-v1:0
  - 入力トークン：12
  - 出力トークン：94
  - 合計トークン：106
  - Lambda実行時間：3328.11 ms
  - 課金対象時間：3695 ms

  **公開範囲**
  Web画面はインターネットからアクセスできるが、
  Cognitoに登録されたユーザーのみログインできる。
  自由なユーザー登録はできない。
  未認証のAPIアクセスはHTTP 401で拒否された。

  **システム構成**
  - S3：フロントエンドのファイル保存
  - CloudFront：Webコンテンツの配信
  - Cognito：ユーザー認証
  - API Gateway：API受付と認証
  - Lambda：チャット処理
  - Bedrock：AIモデルによる回答生成
  - IAM：各サービスの実行権限管理
  - CloudWatch：実行ログの記録
  - Terraform：インフラ構成管理
  - S3（state用）：Terraformの状態管理

  terraform state listで管理対象リソース36件と
  参照用データ8件を確認した。

  **月額費用試算**

  利用者100人、1人1日10回、月20日利用すると仮定する。

  月間リクエスト数：100 × 10 × 20 = 20,000回

  Nova Liteのオンデマンド推論単価：
  - 入力：100万トークンあたり0.06 USD
  - 出力：100万トークンあたり0.24 USD

  入力：12 × 20,000 = 240,000トークン
  出力：94 × 20,000 = 1,880,000トークン

  入力費用：0.24 × 0.06 = 0.0144 USD
  出力費用：1.88 × 0.24 = 0.4512 USD

  合計：月額0.4656 USD
  1 USD = 150円と仮定すると約70円。

  無料利用枠適用前のBedrock推論料金のみの試算であり、
  Lambda、API Gateway、CloudFront、S3、Cognito、
  CloudWatchなどの費用は含まない。

  参考：
  https://aws.amazon.com/bedrock/pricing/
  https://modeleol.com/pricing

- AI ツールを使った箇所と、自分で確かめた範囲：

  ChatGPTを利用し、作業手順の確認、エラーの原因調査、
  Terraformのplanの確認、ログの分析、費用試算、
  解答の整理を行った。

  コマンドの実行、AWSへの認証、ブラウザでのログイン、
  チャットの送信、未認証アクセスの確認、
  TerraformのstateとLambdaのログの取得は自分で行った。

- 気づき・疑問：

  今回のような短い質問ではAIモデルの推論費用は
  非常に小さいことが分かった。

  ただし、会話履歴が長くなれば入力トークンも増えるため、
  実際の運用費用は利用方法によって変化する。

  また、AIによる回答の品質だけでなく、認証、権限、
  ログ管理、インフラの状態管理まで含めて設計することが
  AIサービスの運用には必要だと感じた。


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

## 片付け

- 片付けの状況：済
- `terraform destroy` の最後の行：
  Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除：
  バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。

