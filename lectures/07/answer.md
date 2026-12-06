# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
  ```
  Plan: 36 to add, 0 to change, 0 to destroy.
  ```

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

- STEP 4 の apply の最後の行：
  
  ```
  Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
  ```

- STEP 4 の `cloudfront_distribution_id`：
  ```
  `cloudfront_distribution_id`: "EHLK2U8PU31OB"
  ```

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
     ```text
     HTTP/2 401 
     ```


- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
    ```text
    2026-12-05T03:33:41.660000+00:00 2026/12/05/[$LATEST]77edcb3438e4400eb5f43e9176b966e7 Using model: us.amazon.nova-lite-v1:0
    2026-12-05T03:33:45.665000+00:00 2026/12/05/[$LATEST]77edcb3438e4400eb5f43e9176b966e7 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできるでしょうか？質問や話題があれば、ぜひ教えてくださいね！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 968, "outputTokens": 27, "totalTokens": 995, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
    2026-12-05T03:33:45.667000+00:00 2026/12/05/[$LATEST]77edcb3438e4400eb5f43e9176b966e7 REPORT RequestId: 1316f3a5-6f64-4fe0-a0dc-215c8e11863a    Duration: 5756.12 ms    Billed Duration: 6108 ms Memory Size: 128 MB      Max Memory Used: 92 MB  Init Duration: 351.26 ms
    2026-12-05T03:33:50.716000+00:00 2026/12/05/[$LATEST]77edcb3438e4400eb5f43e9176b966e7 Using model: us.amazon.nova-lite-v1:0
    2026-12-05T03:33:52.098000+00:00 2026/12/05/[$LATEST]77edcb3438e4400eb5f43e9176b966e7 Bedrock response: {"output": {"message": {"content": [{"text": "そうですね、今日はいい天気ですね！天気の良さを楽しみながら、外出やアクティビティを楽しむのもいいですね。\n\n天気の良い日は、日光を浴びて気分が晴れやかになったり、体内時計が整ったりする効果があります。また、外で活動することで、ストレスを軽減したり、体を動かしたりする効果もあります。\n\n天気の良い日は、散歩やジョギング、サイクリング、ピクニック、スポーツ観戦など、さまざまなアクティビティを楽しむことができます。また、天気の良い日は、屋外でのワークショップやイベントも開催されることが多いので、地域のイベントカレンダーをチェックしてみるのもいいかもしれません。\n\n天気の良い日は、自然の美しさを堪能したり、リフレッシュしたりする絶好の機会です。ぜひ、天気の良さを存分に楽しんでくださいね！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 1005, "outputTokens": 202, "totalTokens": 1207, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
    2026-12-05T03:33:52.100000+00:00 2026/12/05/[$LATEST]77edcb3438e4400eb5f43e9176b966e7 REPORT RequestId: 906a8ba2-770e-42a6-960f-e5fc0b1b1de0    Duration: 1385.10 ms    Billed Duration: 1386 ms Memory Size: 128 MB      Max Memory Used: 92 MB
    ```

- 気づき・疑問：
  - 最初は、どのファイルが、どのように作られて AWS に送られるのか分からなかった。`npm run build` で使われる `package.json` や、 `build` の内容を追っていくことで、チャットボットで使うHTMLコードや JavaScriptなどを確認することができた。また、 `npm run dev` でViteを起動し、Reactで作られたチャット画面をローカルのブラウザで確認することができた。
  - `.tf` は手元で Terraform が読み、そこに書いた設定が AWS に反映されることが分かった。
  - 実際に公開したチャットボットのログについて、Lambdaの実行ログは Amazon CloudWatch Logsに記録され、使用したモデル、入出力のトークン数、実行時間を確認できることが分かった。
  - チャットボットの仕組みを作っているバックエンドの処理については、ソースコードをどこまで読み解く必要があるのか分からなかった。全部を理解することがよいとは思いつつも、AIが進歩し、細かい機能は「質問」と「応答」で確認ができるようになっており、現実問題としてどこまでAI側に任せてよいのか知りたい。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：
  - 発展1

- やったこと：
  - AWS 上に認証付きチャットボットをデプロイした。
  - Bedrock の出力上限とシステムプロンプトをそれぞれ変更し、回答の長さと終わり方を比較した。
  - 発展1では接続先を Gemini API に切り替え、チャットボットから回答を受け取れることを確認した。

- 基礎の記録（動作・公開範囲・構成・月額試算）：
  - 動作・公開範囲：演習どおりに進めることで、ログイン後はチャットを利用できた。認証なしで API を呼ぶと HTTP 401 が返った。
  - 構成：画面配信、認証、回答生成、ログ記録を担う AWS リソースを確認した。
  - 月額試算：連続10回の質問で使ったトークン数を集計した。100人が1日10回、月20日利用する場合の Bedrock 推論利用料金は、月約4.25ドル（約680円）と試算した。

- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI には、Terraform の差分の読み方、ログの集計、Gemini API への切り替え方を相談した。
  - 自分で設定とコードを編集し、Terraform の plan と apply を実行した。
  - チャットボットに同じ質問を送り、画面の回答とログの出力トークン数・終了理由を照らし合わせて確認した。

- 気づき・疑問：
  - 当初、文字数とトークン数を誤認しており、当初は512文字が上限だと思っていたが、644文字の回答が生成され、401トークンで完結したログを見て、出力トークンと文字数の違いに気付いた。
  - Gemini APIでは時間帯によって回答が得られにくい時があるが、例えば混雑によるエラーが返ったときに、AWS BedrockのAIに切り替えて使えるようにすると、精度を保ちつつ、機能を安定させることができると感じた。
  - チャットボットのウェブ画面上に、入出力トークン数や累積費用などを表示すると、実際に使うときの感覚が視覚的に分かると思った。
  - 今回はシンプルなチャットボット機能だったが、このアプリを公開するためには多くのソースコードと、デプロイの手順が必要だと体感できた。実際のツール開発の大変さに気付くことができた。
  - 実際の開発であれば、ツールの規模に応じてどの程度の人員が割り当てられるのか、実際の開発環境について疑問に思った。今の生成AIを活用すれば数名で開発してしまうのか、またチームによる開発要領についても知りたいと思った。

### 基礎の記録
| 記録すること | 書く内容 |
|---|---|
| 動作 | ログで確かめたこと（時刻、使ったモデル、トークン数、実行時間） |
| 公開範囲 | 画面の URL・API・サインアップを、誰が使えるか。ログインしないと何ができないか |
| 構成 | 「演習で作るアプリ」の表の役割が、どのリソースにあたるか（`terraform state list` で一覧を表示できます） |
| 月額試算 | 下の手順で計算した、推論の月額と、その前提 |

#### 動作
|項目     |結果（１質問分）|
|---      |---|
|時刻     |2026-12-05 03:33:41 UTC| 
|使用モデル|us.amazon.nova-lite-v1:0 |
|トークン数|入力は968トークン、出力は27トークン |
|実行時間  |5,756.12 ms|

#### 公開範囲
  - URL: 公開URLを知っている人はログイン画面を開くことができる。
  - API: 認証済みであれば呼び出し可能。認証無しでチャットAPIを呼ぶとHTTP 401が返り、呼び出し不可だった。
  - サインアップ： 利用者自身によるサインアップは無効で、管理者が登録したユーザーだけがログインできる。
  - ログインしないと、チャットボットを利用することができない。

#### 構成
| タイトル | リソース | 役割 |
|---|---|---|
| 画面の配信（CloudFront） | `aws_cloudfront_distribution.website` | S3 の画面ファイルをブラウザに配信する。 |
| 画面ファイルの保存（S3） | `aws_s3_bucket.website` | ビルドした HTML・CSS・JavaScript を保存する。 |
| 利用者の認証（Cognito） | `aws_cognito_user_pool.chatbot` | 登録ユーザーのログインを処理し、認証トークンを発行する。 |
| API の入口（API Gateway） | `aws_api_gateway_rest_api.chatbot` | 認証トークンを確認し、質問を Lambda に渡す。 |
| アプリの処理（Lambda） | `aws_lambda_function.chat` | 質問を受け取り、Bedrock を呼び出して回答を返す。 |
| 回答の生成（Bedrock） | `us.amazon.nova-lite-v1:0` (Amazon Nova Lite)| モデルが回答を生成する。 |
| ログの保存（CloudWatch Logs） | `aws_cloudwatch_log_group.chat_lambda` | 使用モデル、Bedrock の応答、Lambda の実行時間を記録する。 |

#### 月額試算

  - 前提条件

    利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回

    1日あたり10件の連続した投稿があると想定した場合の入出力トークン数例

     | 質問 | ログ時刻 | 入力トークン | 出力トークン |
     |---:|---|---:|---:|
     | 1 | 10:41:00 | 143 | 87 |
     | 2 | 10:41:19 | 246 | 112 |
     | 3 | 10:41:42 | 377 | 512 |
     | 4 | 10:42:11 | 917 | 512 |
     | 5 | 10:42:41 | 1,460 | 512 |
     | 6 | 10:43:42 | 1,984 | 512 |
     | 7 | 10:43:56 | 2,509 | 512 |
     | 8 | 10:44:20 | 3,037 | 512 |
     | 9 | 10:52:11 | 3,559 | 512 |
     | 10 | 10:52:30 | 4,024 | 512 |
     | **合計** | | **18,256** | **4,295** |

  - 費用

    モデル： `Amazon Nova Lite`

    |区分|費用(1Mトークン)|
    |---|---|
    |入力 | 0.06ドル |
    |出力 | 0.24ドル |

  - 月額の試算
    
    推論モデルの月額試算の結果、約4.25ドル（約680円）となった。

    | 区分 | 実測10回のトークン数 | 実測10回の料金（米ドル） | 月間トークン数 | 月額（米ドル） |
    |---|---:|---:|---:|---:|
    | 入力 | 18,256 | 0.00109536 | 36,512,000 | 2.19072 |
    | 出力 | 4,295 | 0.00103080 | 8,590,000 | 2.06160 |
    | **合計** | **22,551** | **0.00212616** | **45,102,000** | **4.25232** |

    ※月額約4.25ドルは、無料利用枠を差し引く前のBedrock推論利用料として算出。Lambdaなど他のAWSサービスの料金は計算に含まない。


### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

#### 実装1: MaxTokensを 512 から 256 へ変更する
- 変更したところと理由：
  - `simplechat/lambda/index.py` の `maxTokens` を512から256に変更し、同じ質問で回答の長さがどう変わるかを確かめた。

- plan の差分（最後の行と、変わるリソース）：
  - `Plan: 0 to add, 1 to change, 0 to destroy.`。
  - 更新対象は `aws_lambda_function.chat` のみで、既存の関数をそのまま更新した。

- 変更の前後の結果：
  - Amazon Bedrock でできることを同じ文面で質問した。
  - 入力は前後とも7トークン、出力は変更前が512、変更後が256だった。
  - どちらも `stopReason` は `max_tokens` で、回答は上限に達して途中で終了した。

- 戻し方と、戻した結果：
  - `simplechat/lambda/index.py` の `maxTokens` を256から512に戻し、`terraform plan` で Lambda 関数1件だけの更新を確認してから適用した。
  - 同じ質問を送ると、入力7・出力471トークンで `end_turn` となり、変更時の上限256を超えて回答を最後まで生成できた。


#### 実装2: システムプロンプトで512トークン以内で回答するように指示する

- 変更したところと理由：
  - 変更箇所： `simplechat/lambda/index.py` の `request_payload` に、「回答は512トークン以内で完結させてください。まず結論を述べ、長くなりそうな場合は要点を3つまでに絞り、最後の文まで書き切ってください。」というシステムプロンプトを追加した。
  - 理由：長い回答が512トークンの上限に達し、文の途中で終わることがあったため、出力上限は512のまま、モデルのプロンプトに要点を絞るよう指示し、回答を最後まで書き切れるか確かめた。

- plan の差分：
  - `Plan: 0 to add, 1 to change, 0 to destroy.`。
  - 更新対象は `aws_lambda_function.chat` のみだった。

- 変更の前後の結果：
  - 変更前は、前記月額試算のように、出力トークン数の上限（512トークン）に達することがあった。
  - 同じ質問（Amazon Bedrockでできることは？）に対する回答は、システムプロンプト追加前の471トークンから、追加後は176トークンまで短くなった。
  - 変更後は、長文回答を想定した質問を問いかけたが、512トークン以内で回答を生成した。
  - 3番目の質問のように、1000字での要約を求めた回では、990字、512トークンで回答が生成されたが、その内容は文章の途中で終了していた。停止理由は、 `max_tokens` であり、要点を絞るように指示をしていても、上限までに回答が完結しない場合があることが分かった。

  | 質問 | システムプロンプト | 回答の文字数 | 出力トークン数 | 結果 |
  |---|---|---:|---:|---|
  | Amazon Bedrockでできることは？ | 追加前 | 933字 | 471 | `end_turn`（完結） |
  | Amazon Bedrockでできることは？ | 追加後 | 351字 | 176 | `end_turn`（完結） |
  | 会話履歴を扱う3つの方法を比較 | 追加後 | 644字 | 401 | `end_turn`（完結） |
  | AWSの特徴とメリットを1000文字で要約 | 追加後 | 990字 | 512 | `max_tokens`（途中終了） |

- 戻し方と、戻した結果：
  - `request_payload` から `system` の行を削除し、Lambda 関数1件の更新を適用した。
  - 復元後のLambdaログで、リクエストに `system` が含まれず、 maxTokens が512のままであることを確認した。


### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
  - 接続先は、Google の Gemini API（`generateContent`）。
  - モデルは `gemini-3.5-flash-lite` を使用した。

- API の仕様（認証・リクエストとレスポンスの形）：
  - `generateContent` に POST し、`x-goog-api-key` ヘッダーで認証した。
  - 質問は `contents[0].parts[0].text` に入れ、回答は `candidates[0].content.parts[0].text` から取得できた。
  - `curl`でAPIを直接呼び出すと、質問（3行の要約依頼有）に対して HTTP 200 と3行の回答が返り、`usageMetadata` で入力9・出力76・合計85トークンを確認した。

- API キーの渡し方：
  - APIキーを AWS Secrets Manager に保存し、Lambda には環境変数でシークレットの ARN を渡した。
  - Lambda は実行ロールの権限でキーを取得し、Gemini API へのリクエストの `x-goog-api-key` ヘッダーに設定した。

- 観測した失敗と、その原因・修正の根拠：
  - 今回、APIの呼び出しは成功したが、APIを直接呼び出したときは質問内容（同じ3行の要約依頼）に対し、 `curl` で直接呼び出したときは3行、チャットボットで呼び出したときは1文の回答が表示された。どちらも呼び出しには成功したが、この回答の違いの原因は特定できなかった。

- 動作の結果（Lambda のログなど）：
  - チャットボットでの会話に成功した。
  - Lambda のログで接続先モデルが `gemini-3.5-flash-lite` であることを確認した。入力9・出力37・合計46トークンで、終了理由は `STOP` だった。3行の回答を求めたところ、画面には1文で表示された。
  - チャットボット内で、モデル名を確認したところ、「Googleが開発したAIモデル「Gemini（ジェミナイ）」です。」という回答を得た。

- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：
  - `index.py` と `lambda.tf` を Bedrock 版に戻し、`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` に戻した。
  - `terraform plan` の結果は `Plan: 0 to add, 1 to change, 1 to destroy.` だった。更新対象は Lambda 関数、削除対象は Gemini API キーの読み取り用 IAM ポリシーだった。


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
- `terraform destroy` の最後の行：
  ```text
  Destroy complete! Resources: 37 destroyed.
  ```

- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
  ```text
  バケット simplechat-tfstate-xxxxxxxxxxxx-us-east-1 を削除しました。
  ```
