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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：EV5297UWATML0
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T05:35:46.506000+00:00 2026/12/05/[$LATEST]ca66a891c21142cc8549b077ff4d025e Using model: us.amazon.nova-lite-v1:0
2026-12-05T05:35:49.011000+00:00 2026/12/05/[$LATEST]ca66a891c21142cc8549b077ff4d025e Bedrock response: {"output": {"message": {"content": [{"text": "「Bedrock」は英語で「基盤」や「土台」を意味する言葉です。具体的な使用例によって異なるニュアンスがあります：\n\n1. **地質学**:\n   - 地球科学や地質学の文脈では、Bedrockは露出した岩盤や、土壌や堆積物に覆われていない最下層の岩盤を指します。これは地表の下にある固体岩石層のことです。\n\n2. **比喩的使用**:\n   - 比喩的に使用されると、Bedrockは基盤、根本、または重要な要素を意味します。例えば、組織の基本理念や価値観を指すことができます。\n\n3. **テクノロジー**:\n   - マイクロソフトの「Bedrock」は、クラウドコンピューティングと人工知能サービスを組み合わせた新しいプラットフォームの名前です。これにより、開発者がAIモデルをより効率的に構築し、デプロイできるよう支援されます。\n\nこれらの例から分かるように、Bedrockは様々な分野で異なる意味を持っていますが、いずれの場合も根本的な支えや基盤を意味します。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 4, "outputTokens": 266, "totalTokens": 270, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T05:35:49.028000+00:00 2026/12/05/[$LATEST]ca66a891c21142cc8549b077ff4d025e REPORT RequestId: 41e03b0c-e4c5-439d-91d3-72cd05cad837    Duration: 4250.54 ms    Billed Duration: 4518 ms       Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 267.17 ms
2026-12-05T05:38:45.490000+00:00 2026/12/05/[$LATEST]ca66a891c21142cc8549b077ff4d025e Using model: us.amazon.nova-lite-v1:0
2026-12-05T05:38:47.533000+00:00 2026/12/05/[$LATEST]ca66a891c21142cc8549b077ff4d025e Bedrock response: {"output": {"message": {"content": [{"text": "地球科学（ちきゅうかがく、英語: Earth Science）は、地球の物理的、化学的、生物学的、および環境的側面を研究する科学の一分野です。地球科学は広範囲にわたり、さまざまな分野に分かれており、以下に主な分野を挙げます：\n\n1. **地質学 (Geology)**：\n   - 地球の物理的構造と物質、地球の歴史、地球のプロセス（火山活動、地震、侵食、堆積など）を研究します。\n\n2. **気象学 (Meteorology)**：\n   - 大気の動きと気象現象（雨、雪、嵐、台風など）を研究します。\n\n3. **気候学 (Climatology)**：\n   - 気候の長期的なパターンと変動を研究します。\n\n4. **海洋学 (Oceanography)**：\n   - 海洋の物理的、化学的、生物学的、地質学的側面を研究します。\n\n5. **氷河学 (Glaciology)**：\n   - 氷河や永久凍土などの氷の形態とそれらの動きを研究します。\n\n6. **環境科学 (Environmental Science)**：\n   - 自然環境と人間活動の相互作用、環境問題とその解決策を研究します。\n\n7. **地球物理学 (Geophysics)**：\n   - 地球の物理的特性（重力、磁場、地震波など）を研究します。\n\nこれらの分野は互いに関連しており、地球のシステム全体を理解するために総合的に研究されることがあります。地球科学は気候変動、自然災害の予測と防止、資源の探査と管理など、現代社会にとって非常に重要な役割を果たしています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 280, "outputTokens": 420, "totalTokens": 700, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T05:38:47.546000+00:00 2026/12/05/[$LATEST]ca66a891c21142cc8549b077ff4d025e REPORT RequestId: d154c90c-77ac-46be-87f6-28e4e1a674dc    Duration: 2056.24 ms    Billed Duration: 2057 ms       Memory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：1回目の回答で、Bedrockを「マイクロソフトのサービス」と誤って説明していた（実際はAWSのサービス）。LLMの回答は、固有名詞を含めて、自分で確かめる必要があると実感した。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：演習のアプリをTerraformでデプロイし、動作・公開範囲・構成・月額を確認した
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：ログイン後に質問を2回送り、どちらも回答が返った。Lambdaのログで、使ったモデルは us.amazon.nova-lite-v1:0（共有Bedrockではなく自分のアカウント）。1回目は入力4・出力266トークン、実行時間約4.25秒（初回の起動時間267 msを含む）。2回目は入力280・出力420トークン、実行時間約2.06秒（実行環境を再利用）。使ったメモリは90 MBで、設定の128 MBに収まった。
 
  - 公開範囲：画面は、S3を直接公開せず、CloudFront経由でだけ配信される（S3はパブリックアクセスをすべてブロック、CloudFrontからのHTTPSのみ）。チャットのAPIは、Cognito認証を必須にしており、ログインなしで呼ぶと401（Unauthorized）が返ることを確かめた。ログインできるのは `allowed_emails` に書いたアドレスだけで、画面からのサインアップはできない設定。
  
  - 構成：画面の配信はCloudFront、画面ファイルの保存はS3、認証はCognito（ユーザープールとクライアント）、APIの入口はAPI Gateway（`/chat`、POST）、処理はLambda（Python 3.14、タイムアウト30秒、メモリ128 MB）、回答の生成はBedrock（Nova Lite。Lambdaに `bedrock:InvokeModel` などの権限を付与）、ログはCloudWatch Logs（保持7日）。このほか、stateを保存するS3バケットがある。
  
  - 月額試算：利用者100人 × 1日10回 × 20日 ＝ 20,000回／月と仮定。1回あたりは、2回目のログの入力280・出力420トークンを使用。Nova Liteの単価は入力$0.06・出力$0.24（100万トークンあたり）。推論の月額 ＝ 20,000 ×（280 × 0.06 ＋ 420 × 0.24）÷ 1,000,000 ＝ 約$2.35。Lambda・API Gateway・CloudFront・S3・CloudWatch Logsの料金は、この金額に含めていない（無料利用枠の条件とあわせて、別に確かめる）。

- AI ツールを使った箇所と、自分で確かめた範囲：AI（Claude）を、手順の説明、用語（VM・コンテナ・関数、plan・stateなど）の質問、planやログの読み方の確認、月額試算の計算の確認に使った。コマンドの実行（ログイン、Terraformのinit・plan・apply、ブラウザでのログインと質問、curl、ログの取得）は自分で行い、結果を自分の画面で確かめた。（AIの説明のうち、単価は資料の値を使ったので、最新の料金ページでの確認は別途行う。）
- 気づき・疑問：1回目の回答で、Bedrockを「マイクロソフトのサービス」と説明していた（実際はAWSのサービス）。小さいモデルは固有名詞を誤ることがあり、LLMの出力は自分で確かめる必要があると実感した。また、実行時間のほとんどがBedrockの待ち時間で、初回はコールドスタートの分だけ長くなる点が印象に残った。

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
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-ID-us-east-1 を削除しました。
