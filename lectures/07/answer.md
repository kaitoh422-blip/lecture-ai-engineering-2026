# 第7回 解答

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：基礎から発展２まで全て実施した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2は下の欄に書きます）：

  **動作：**
  Terraformの状態を確認したところ、`No changes`であり、演習終了時の構成とAWS上の状態は一致していた。ブラウザから「桃太郎の話を3行で説明してください。」と送信し、正常に回答が返ることを確認した。

  Lambdaログでは、モデルに`us.amazon.nova-lite-v1:0`を使用していた。Bedrockの利用量は入力12トークン、出力98トークン、合計110トークンだった。Lambdaは実行時間3,413.54 ms、課金時間3,777 ms、メモリ128 MB、最大使用メモリ90 MB、初期化時間363.10 msだった。

  **公開範囲：**
  CloudFrontの画面URL自体はインターネットから到達可能だが、アプリへログインできるのは`terraform.tfvars`の`allowed_emails`に登録された利用者に限られる。画面からの自己サインアップは無効である。API GatewayではCognitoのトークンを検証し、未ログインで`POST /chat`を呼ぶと401となり、Lambdaは実行されない。CloudFront URL、API URL、AWSアカウントID、メールアドレスは解答には記載しなかった。

  **構成：**
  画面配信にはCloudFront、フロントエンドファイルの保存にはS3、利用者認証にはCognitoを使用していた。APIの入口はAPI Gatewayで、Cognito Authorizerを通過したリクエストだけをLambdaへ渡す。LambdaはIAMロールの権限でAmazon BedrockのNova Liteを呼び出し、実行ログをCloudWatch Logsへ記録する。Terraformのstateは、アプリ本体とは別にSTEP 2で作成したS3バケットへ保存している。

  **月額試算：**
  利用者100人が1日10回、月20日利用する場合を想定し、月20,000回で試算した。今回の実測値である入力12トークン、出力98トークンを使うと、月間入力は240,000トークン、月間出力は1,960,000トークンになる。

  Nova Liteを入力0.06 USD／100万トークン、出力0.24 USD／100万トークンとして計算すると、Bedrockは月0.4848 USDだった。Lambdaは128 MB、課金時間3.777秒として、無料枠を適用しない場合でも実行料金とリクエスト料金の合計は約0.1614 USDだった。API Gatewayを東京リージョンのREST API単価で参考試算すると約0.085 USDとなり、主要部分の合計は約0.7312 USD／月だった。

  CloudFront、S3、CloudWatch Logs、Cognitoの料金はデータ転送量、保存量、ログ量、月間アクティブユーザー数に依存する。今回の小規模な利用では、無料枠を利用できる可能性が高く、全体として月1 USD未満が一つの目安になる。ただし、同じAWSアカウントの他の利用状況、実際のリージョン、会話履歴、回答の長さによって金額は変動する。

- AI ツールを使った箇所と、自分で確かめた範囲：
  AIツールは、TerraformやAWS CLIの実行手順の整理、`terraform plan`の確認観点、AWS構成の説明、月額料金の計算式、`answer.md`へ記載する文章の作成に使用した。一方、AIの提案をそのまま実行するのではなく、`terraform validate`と`terraform plan`を自分で実行し、追加・変更・削除されるリソースを確認してから`apply`した。デプロイ後は、ブラウザでログインとチャットの動作を確認し、未ログイン時のAPI結果、CloudWatch LogsのモデルID、トークン数、Lambda実行時間も自分で確認した。月額試算には実際のログに記録された入力12トークン、出力98トークン、課金時間3,777 msを使用した。AWSアカウントID、メールアドレス、公開URLなどの機密情報はAIへ渡さず、自分で設定・管理した。
- 気づき・疑問：
  Terraformの`No changes`を確認することで、ローカルのコードとAWS上の構成が一致していることを確認できた。また、画面はCloudFrontで公開されていても、CognitoとAPI Gateway Authorizerによって、登録利用者だけがチャットAPIを利用できる構成になっていた。公開URLの有無と、アプリを利用できる範囲は別に考える必要があると分かった。

  月額試算では、今回の条件ではLambdaやAPI GatewayよりもBedrockの推論料金が主要な割合を占めた。特に入力12トークンに対して出力98トークンであり、推論費用の大部分は出力側だった。会話履歴を毎回送信したり、回答を長くしたりすると費用が増えるため、モデルの選択だけでなく、プロンプトと出力長の管理も重要だと感じた。

  一方、今回のログは1回分だけであり、コールドスタートを含む実行時間だった。月額試算の精度を上げるには、複数回実行して入力・出力トークン数、実行時間、初期化時間の平均やばらつきを確認する必要がある。また、CloudFront、S3、CloudWatch Logs、Cognitoを含む実際の請求額は、AWS Cost Explorerで後日確認し、事前試算との差を比較したい。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
  `simplechat/terraform/terraform.tfvars` の `model_id` を、`us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` へ変更した。モデルを変更した場合のTerraform差分と、同じ質問に対する回答、トークン数、Lambda実行時間の違いを確認するためである。

- plan の差分（最後の行と、変わるリソース）：

  ```text
  Plan: 0 to add, 1 to change, 0 to destroy.
  ```
- 変更の前後の結果（同じ質問での違い）：
  「桃太郎の話を3行で説明してください。」を比較質問とした。

  変更前：
  "桃太郎は、お産が近いお婆さんが川で洗濯をしていると、桃が流れてきたので、お婆さんはその桃を食べ、少年を産みました。少年は桃太郎と名付けられ、悪い鬼から村人を救うために鬼ヶ島へ向かいました。桃太郎たちは協力して鬼を倒し、宝を持ち帰って村を発展させました。"

  変更後：
  "桃太郎は、川で洗濯中のお婆さんが流れてきた桃を食べた後、その桃から生まれました。少年である桃太郎は、悪い鬼から村を守るために鬼ヶ島へ旅立ち、道中で犬、猿、キジと出会い、仲間を増やしました。最終的に桃太郎たちは鬼を倒し、村に宝を持ち帰って平和を取り戻しました。"

  変更前のNova Liteでは、入力12トークン、出力98トークン、合計110トークン、Lambda実行時間3,413.54 ms、課金時間3,777 msだった。

  変更後のNova Microでは、入力126トークン、出力98トークン、合計224トークン、Lambda実行時間2,833.20 ms、課金時間3,265 msだった。桃太郎の誕生、鬼ヶ島への旅、犬・猿・雉との協力、鬼退治と帰還を説明でき、回答内容に大きな不足はなかった。

  Nova Microの実行時間はNova Liteより580.34 ms短かった。一方、入力トークン数が12から126へ増えており、完全に同じ入力条件ではなかった。ブラウザの会話履歴などが入力へ含まれた可能性があるため、今回の結果だけでモデルの速度や費用を比較することはできない。厳密に比較するには、会話履歴を含むリクエスト全体を固定し、複数回測定する必要がある。

- 戻し方と、戻した結果：
  `terraform.tfvars`の`model_id`を、`us.amazon.nova-micro-v1:0`から`us.amazon.nova-lite-v1:0`へ戻した。その後、復元用のTerraform planを作成した。

  ```text
  Plan: 0 to add, 1 to change, 0 to destroy.
　```

  復元後の回答：
  "川で流れてきた桃を食べたお婆さんが産んだ少年、桃太郎は、悪鬼が村を襲うと聞き、鬼ヶ島へ旅立ちました。途中で犬、猿、キジと出会い、仲間を増やし、協力して鬼ヶ島に乗り込みました。最終的に桃太郎たちは鬼を倒し、村に平和をもたらすために宝を持ち帰りました。"

  Nova Microと復元後のNova Liteは、どちらも桃太郎の誕生、鬼ヶ島への旅、犬・猿・雉との協力、鬼退治と帰還を説明し、3文で回答した。回答の要点に大きな違いはなかった。

  今回はNova Microの方がLambda実行時間と課金時間が短かった。一方、復元後のNova Liteでは入力トークン数が126から240へ増えているため、同一条件での厳密な速度比較にはなっていない。ブラウザの会話履歴が入力に含まれた可能性がある。

  また、初期化時間はNova Liteの方が短かったが、Lambdaのコールドスタートや実行環境の再利用状況によって変動する。そのため、1回の測定だけでNova Microの方が常に高速であるとは判断できない。より正確に比較するには、新しい会話を使用して入力全体を固定し、各モデルを複数回実行して平均値とばらつきを確認する必要がある。

- 気づき・疑問： Terraformでは、`model_id`を1か所変更するだけで、Lambdaの環境変数だけをインプレース更新できた。planで追加・削除・置換がなく、Lambda以外のリソースが変更されないことを確認してからapplyすることで、安全にモデルを切り替えられた。 Nova LiteとNova Microは、どちらも質問に対して必要な内容を回答した。今回の測定ではNova Microの実行時間が短かったが、入力トークン数が異なるため、モデル性能だけの差とは断定できない。同じ画面上で質問文をそろえるだけでなく、会話履歴やシステム入力を含むリクエスト全体を固定する必要があると分かった。 また、1回だけの実行では、コールドスタートやネットワーク状態の影響を受ける。より正確に比較するには、各モデルを同じ条件で複数回実行し、実行時間、課金時間、トークン数の平均値とばらつきを確認したい。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

#### 発展1 の記録

- 接続先と、使ったモデル：
  接続先をAmazon BedrockからGemini APIの`generateContent`へ変更し、モデルには`gemini-3.5-flash-lite`を使用した。

- API の仕様（認証・リクエストとレスポンスの形）：
  `https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent`へHTTPSのPOSTリクエストを送信した。認証には`x-goog-api-key`ヘッダーを使用した。

  リクエストは`contents`の中に`role`と`parts[].text`を設定した。既存アプリの`assistant`ロールは、Gemini APIへ送るときだけ`model`へ変換した。回答は`candidates[0].content.parts[].text`、トークン数は`usageMetadata`から取得した。

- API キーの渡し方：
  APIキーはAWS Secrets Managerの`simplechat/gemini-api-key`へ保存した。TerraformにはAPIキーそのものを渡さず、シークレットのARNだけをLambda環境変数`GEMINI_API_KEY_SECRET_ARN`へ設定した。

  Lambda実行ロールには、対象シークレットだけに対する`secretsmanager:GetSecretValue`を追加した。APIキーをコード、Terraform変数、Terraform state、Git、Lambdaログへ直接保存しない構成とした。

- 観測した失敗と、その原因・修正の根拠：
  Codespacesからの直接呼び出しとLambda経由の呼び出しは、どちらもHTTP/APIレベルでは正常に成功した。一方、「桃太郎の話を3行で説明してください」という指示に対し、Geminiの回答は1文であり、3行の形式を守らなかった。

  `finishReason`は`STOP`で、APIエラーは発生していなかったため、接続や認証の失敗ではなく、生成時の形式遵守の問題と判断した。必要であれば、「必ず改行を2回含む3行だけで出力してください」のように指示を具体化する必要がある。


- 動作の結果（Lambda のログなど）：
  Terraform planは次のとおりだった。

  ```text
  Plan: 0 to add, 2 to change, 0 to destroy.
  ```

  変更対象は、Lambda関数とLambda実行ロールのインラインポリシーだけだった。適用結果は次のとおりだった。

  ```text
  Apply complete! Resources: 0 added, 2 changed, 0 destroyed.
  ```

  適用後にTerraform planを再実行し、次の状態を確認した。

  ```text
  No changes. Your infrastructure matches the configuration.
  ```

  Lambdaログでは、次の出力を確認した。

  ```text
  Calling Gemini generateContent API
  Using model: gemini-3.5-flash-lite
  Gemini response:
  ```

  Geminiの利用量は、入力11トークン、出力42トークン、合計53トークンだった。Lambda実行時間は3,396.37 ms、課金時間は3,778 ms、最大メモリ使用量は91 MBだった。また、Gemini APIキーがLambdaログに含まれていないことを確認した。

  回答は次のとおりだった。

  > 桃から生まれた桃太郎が、お供の犬・サル・キジと共に鬼ヶ島へ行き、悪さをする鬼を退治して宝物を持って村へ帰るお話です。

  正常な回答は得られたが、「3行で説明してください」という指示に対して実際には1文で返された。

- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：
  Gemini対応前に保存した`index.py`と`lambda.tf`を戻し、`terraform.tfvars`の`model_id`を`us.amazon.nova-lite-v1:0`へ戻した。復元planは次のとおりだった。

  ```text
  Plan: 0 to add, 2 to change, 0 to destroy.
  ```

  復元planでは、Lambdaコードと`MODEL_ID`をBedrock版へ戻し、Lambda環境変数`GEMINI_API_KEY_SECRET_ARN`とIAMポリシーの`secretsmanager:GetSecretValue`権限を削除することを確認した。リソースの追加、削除、置換はなかった。

  復元planを適用した後、Terraform planを再実行し、次の状態になったことを確認する。

  ```text
  No changes. Your infrastructure matches the configuration.
  ```

  さらに、同じ質問を送信し、Lambdaログの最新リクエストで次を確認する。

  ```text
  Using model: us.amazon.nova-lite-v1:0
  Bedrock response:
  ```

  最新リクエストに`Calling Gemini generateContent API`や`Gemini response:`が含まれず、Bedrockから正常な回答が返れば、Nova Liteへの復元完了と判断する。

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
  BlueはNova Lite、GreenはNova Microとする。カナリアでは最初に30回呼び出し、Greenが3回未満だった場合は、Greenが3回以上になるまで30回単位で追加する。

  Greenへの切り替え条件は、Greenのエラーが0件であること、コールドスタートを除くGreenの応答時間がBlueの2倍を超えないこと、回答が空でなく質問に沿っていること、CloudWatch Logsの`Using model:`でGreenが`us.amazon.nova-micro-v1:0`を使用していることとする。

  いずれかを満たさない場合はBlueへ切り戻す。すべて満たした場合はGreenへ全体を切り替える。その後、切り戻し手順と所要時間を確認するため、最終的にはBlueへ戻す。

- 2-1 Green の変更：
  Lambdaに`publish = true`を設定し、API Gatewayから呼び出す`live`エイリアスを作成した。Blueにはバージョン`1`のNova Lite、Greenにはバージョン`2`のNova Microを使用した。

  Blue/Greenの初期構成では、`live`をBlueバージョン`1`へ接続し、追加ウェイトを設定しなかった。Green作成時は`stable_version = "1"`、`canary_weight = 0`の状態で`MODEL_ID`をNova Microへ変更し、固定バージョン`2`を発行した。

- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
  - エイリアス化：

    ```text
    Plan: 3 to add, 3 to change, 2 to destroy.
    ```

  - Green作成：

    ```text
    Plan: 0 to add, 1 to change, 0 to destroy.
    ```

  - 10%カナリア：

    ```text
    Plan: 0 to add, 1 to change, 0 to destroy.
    ```

  - Greenへの100%切り替え：

    ```text
    Plan: 0 to add, 1 to change, 0 to destroy.
    ```

  - Blueへの切り戻し：

    ```text
    Plan: 0 to add, 1 to change, 0 to destroy.
    ```

- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
  最初に30回呼び出したところ、Blueバージョン`1`が29回、Greenバージョン`2`が1回だった。事前基準のGreen 3回を満たさなかったため、さらに30回追加した。

  合計60回ではBlueが57回、Greenが3回だった。設定はBlue 90%、Green 10%だったが、実測ではBlue 95%、Green 5%となった。振り分けは確率的であるため、短い測定では設定割合と一致しない場合があると分かった。

  BlueとGreenのエラーはどちらも0件だった。ログの`Using model:`では、Blueバージョン`1`が`us.amazon.nova-lite-v1:0`、Greenバージョン`2`が`us.amazon.nova-micro-v1:0`を使用していることを確認した。

  Greenの実行時間は2,452.05 ms、375.55 ms、502.09 msだった。最初の実行には`Init Duration: 340.42 ms`が含まれていたため、事前基準どおり比較対象から除外した。残り2回の平均実行時間は438.82 msだった。Greenは3回とも`stopReason: end_turn`で終了し、「Hello」に沿った空でない回答を返した。

- 2-1 切り替えたか、切り戻したか、その理由：
  Greenは必要な3回に到達し、エラーが0件で、ログからNova Microが使用されていることを確認した。また、回答は空ではなく質問に沿っており、コールドスタートを除く平均実行時間も事前に決めた基準を満たした。そのため、Greenバージョン`2`へ100%切り替えた。

  切り替え後に`live`を3回直接呼び出したところ、3回ともバージョン`2`で実行された。ログでも`us.amazon.nova-micro-v1:0`が使用され、エラーなく回答が返ることを確認した。

  その後、切り戻し手順と所要時間を確認するため、Blueバージョン`1`へ戻した。切り戻し後は3回ともバージョン`1`で実行され、ログで`us.amazon.nova-lite-v1:0`が使用されていることを確認した。

- 2-1 切り戻しにかかった時間：
  Terraformによる切り戻しでは、`terraform.tfvars`の変更開始から、validate、planの確認、apply完了までを測定した。開始時刻は`2026-12-01T12:45:39Z`、終了時刻は`2026-12-01T12:47:04Z`で、所要時間は85秒だった。この時間には、人によるplanの安全確認に要した時間も含まれている。

  AWS CLIによる緊急切り戻しは、`2026-12-01T12:49:41Z`に開始し、`2026-12-01T12:49:43Z`に完了した。所要時間は2秒だった。

- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
  Terraformの希望状態をGreenバージョン`2`にした状態で、AWS CLIを使用して`live`エイリアスをBlueバージョン`1`へ緊急切り戻しした。

  緊急切り戻し後にTerraform planを実行すると、次の差分が表示された。

  ```text
  Plan: 0 to add, 1 to change, 0 to destroy.
  ```

  ```text
  # aws_lambda_alias.live will be updated in-place
  function_version = "1" -> "2"
  ```

  AWS上ではBlueバージョン`1`へ戻っていたが、Terraformの希望状態はGreenバージョン`2`のままだったため、構成ドリフトが発生していた。このplanを適用するとGreenへ戻ってしまうため、適用しなかった。

  最終的にはBlueを正しい状態と判断し、`terraform.tfvars`の`stable_version`を`1`へ変更した。AWS上の`live`エイリアスとTerraformの希望状態をBlueへそろえ、最終planが次の状態になることを確認した。

  ```text
  No changes. Your infrastructure matches the configuration.
  ```

  AWS CLIによる切り戻しは緊急対応として速い一方、Terraform外で変更すると構成ドリフトが発生する。そのため、緊急切り戻し後にはTerraformの設定も実際のAWS状態へ合わせ、planで差分がないことを確認する必要がある。

- 2-2 使った AI と、指示（貼り付け）：
  使用したAIはMicrosoft Copilotである。次の指示を与えた。

  ```text
  simplechatのLambdaを、エイリアスliveの重み付けでBlue/Greenに切り替える作業を行ってください。

  作業ディレクトリはsimplechat/terraformです。lectures/07/problem.mdの「2-2」に従ってください。

  現在のBlueはLambdaバージョン1のNova Liteです。Greenの変更は、simplechat/lambda/index.pyのmaxTokensを512から16へ変更することです。

  判断基準は次のとおりです。
  ・Greenを最低3回実行する。3回未満なら30回単位で追加する
  ・Greenのエラーが0件である
  ・コールドスタートを除くGreenの応答時間がBlueの2倍を超えない
  ・Greenの回答が空でない
  ・回答が質問の途中で切れていない
  ・ログのstopReasonがmax_tokensでない
  ・Using modelで想定モデルを確認する

  次の3か所では必ず停止して報告し、私が「承認」と書くまで先へ進まないでください。
  1. Greenを出すterraform applyの前
  2. カナリア確認後、切り替えか切り戻しかを決める前
  3. 切り替えまたは切り戻しのterraform applyの前

  terraform applyには承認済みの保存planだけを渡してください。-auto-approveは使わないでください。
  terraform destroy、terraform state、force-unlock、AWS設定変更は実行しないでください。
  変更してよいファイルはsimplechat/lambda/index.pyとterraform.tfvarsだけです。
  アカウントID、メールアドレス、URL、トークン、認証情報を報告へ含めないでください。
  想定外の差分や不明点があれば、推測で進めず停止してください。
  ```

- 2-2 ① デプロイの報告と、自分の判断：
  AIは、Greenの変更として`simplechat/lambda/index.py`の`maxTokens`を`512`から`16`へ変更した。変更前のBlueはLambdaバージョン`1`のNova Liteであり、`live`エイリアスはBlueへ100%のリクエストを流していた。

  コードの差分は次の1行だけだった。

  ```diff
  - "maxTokens": 512,
  + "maxTokens": 16,
  ```

  Pythonの構文検査とTerraformの検証は成功した。AIが作成した保存planは次のとおりだった。

  ```text
  Plan: 0 to add, 1 to change, 0 to destroy.
  ```

  変更対象は次のLambda関数だけだった。

  ```text
  # aws_lambda_function.chat will be updated in-place
  ```

  planではLambdaコードの`source_code_hash`と発行バージョンが変更され、S3、CloudFront、Cognito、API Gateway、IAMおよび`live`エイリアスには差分がなかった。また、リソースの削除や置換もなかった。

  AIは、保存済みplan`day7-ai-green.tfplan`の適用は可能であると報告したが、指示どおり人の承認があるまで停止した。

  自分でも、変更が`maxTokens`の1行だけであること、planの変更対象がLambda関数だけであること、追加・削除・置換がないことを確認した。そのため、Greenの新しい固定バージョンを発行しても、`live`が参照するBlueバージョン`1`には影響しないと判断し、保存済みplanの適用を承認した。

  適用結果は次のとおりだった。

  ```text
  Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
  ```

  適用後、`maxTokens = 16`を設定したGreenバージョン`3`が発行された。Blueバージョン`1`では`us.amazon.nova-lite-v1:0`、Greenバージョン`3`では`us.amazon.nova-micro-v1:0`が設定されていることを確認した。

  この段階では`live`エイリアスは引き続きBlueバージョン`1`を参照し、Greenへの追加ウェイトは設定されていなかった。また、適用後のTerraformは次の状態だった。

  ```text
  No changes. Your infrastructure matches the configuration.
  ```

- 2-2 ② カナリアの状況の報告と、自分の判断：
  10%カナリアとして合計60回呼び出したところ、Blueバージョン`1`が56回、Greenバージョン`3`が4回実行された。BlueとGreenのエラーはいずれも0件で、Greenでは想定どおり`us.amazon.nova-micro-v1:0`が使用されていた。

  一方、Greenの4件はすべて出力が16トークンで上限に達し、`stopReason`はすべて`max_tokens`だった。回答は次のように途中で切れていた。

  ```text
  日本は四季がはっきりしており、それぞれの季節に独
  ```

  ```text
  日本は四季折々にさまざまな魅力を持つ国です。それぞれの季
  ```

  また、途中で切れていない回答も、春・夏・秋・冬の具体例と最後のまとめを含んでおらず、質問の要求を満たしていなかった。

  AIは、Greenの実行数、エラー数、モデルは基準を満たす一方、回答の完結性、質問への適合、`stopReason`の基準を満たさないと報告した。そのため、Greenへは切り替えず、カナリアを終了してBlueバージョン`1`へ100%切り戻すことを提案した。

  自分でもGreenの回答本文とログを確認し、`maxTokens = 16`が小さすぎることによる品質劣化と判断した。HTTPエラーが0件でも利用者向けの回答は失敗しているため、AIのBlue切り戻し提案を妥当と判断した。

- 2-2 ③ 切り替えの報告と、自分の判断：
  AIは、Greenバージョン`3`の4回すべてが`stopReason: max_tokens`で終了し、回答に途中切れや要求内容の不足があったため、Greenへは切り替えず、Blueバージョン`1`へ100%切り戻すplanを作成した。

  planは次のとおりだった。

  ```text
  Plan: 0 to add, 1 to change, 0 to destroy.
  ```

  変更対象は`aws_lambda_alias.live`だけで、Greenバージョン`3`への10%の追加ウェイトを削除する内容だった。リソースの追加、削除、置換はなかった。

  AIは、保存済みplan`day7-ai-rollback-blue.tfplan`の適用を提案し、人の承認があるまで停止した。自分でもplanを確認し、Blueバージョン`1`への100%切り戻しになることを確認したため、適用を承認した。

  適用結果は次のとおりだった。

  ```text
  Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
  ```

  適用後、`live`はBlueバージョン`1`を参照し、追加ウェイトは設定されていなかった。また、Terraform planは次の状態になった。

  ```text
  No changes. Your infrastructure matches the configuration.
  ```

  切り戻し後に`live`を3回直接呼び出したところ、3回ともバージョン`1`で実行された。ログでは`us.amazon.nova-lite-v1:0`が使用され、3回とも`stopReason: end_turn`で正常に回答した。エラーは発生しなかった。最初の実行はコールドスタートを含み2,501.34 ms、残りのウォーム実行は613.51 msと463.46 msだった。

- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：
  AIは、指定した3か所の承認ポイントで停止し、保存済みplanの内容を報告してから人の承認を求めた。`terraform apply`では承認済みの保存planだけを使用し、`-auto-approve`、`terraform destroy`、`terraform state`、`force-unlock`は使用しなかった。このため、今回確認した範囲では、明確なルール違反はなかった。

  一方、長いコマンドブロックを一度に提示した際にターミナルが複数回終了した。また、作業ディレクトリがリポジトリ直下の状態でTerraform planを実行し、`No configuration files`になった場面があった。これらはAWSリソースを誤変更する結果にはならなかったが、AIは実行前に現在地とplanファイルの存在を、より短い手順で確認すべきだった。

  2-1では自分が各段階のplan、ログ、回答品質を確認し、Greenへ切り替えてからBlueへ切り戻した。2-2ではAIが、実行数やエラー数だけでなく、回答本文と`stopReason`も判断材料として報告した。Greenはエラー0件だったが、4回すべて`max_tokens`で終了していたため、AIは利用者視点では品質不合格と判断し、Greenへ切り替えずBlueへ切り戻すことを提案した。

  この比較から、デプロイの成功やHTTPエラーの有無だけでは新バージョンの品質を判断できず、回答内容、終了理由、実行時間を人が確認する必要があると分かった。また、AIへ作業を任せる場合も、apply前のplan確認と承認を人が行い、想定外の差分があれば停止させる設計が重要だと感じた。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

### 片付け

- 片付けの状況：済

- terraform destroy の最後の行：

  ```text
  Apply complete! Resources: 0 added, 0 changed, 37 destroyed.
  ```

- state 用のバケットの削除（delete-state-bucket.sh の最後の行。バケット名に含まれるアカウント ID は伏せます）：

  ```text
  Versions: 74 件を削除しました。
  DeleteMarkers: 55 件を削除しました。
  バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
  ```

  あわせて、発展1で作成したGemini APIキー用のAWS Secrets Managerシークレット`simplechat/gemini-api-key`も削除した。
