# TrAIClimb — 技術解説

> **"Sync your effort, Drive your logic."**
> サイクリストのトレーニングデータ（FIT ファイル）を解析し、AI がコーチングするトレーニング分析サービス。
> ※ 現在は開発を止めています。ソースコードは非公開のため、ここでは設計と技術の選び方を紹介します。

## できること

- FIT ファイルをアップロードすると自動で解析し、NP・TSS・パワーカーブ（最大平均パワー）などを計算
- パワー・心拍・速度・標高のグラフと、走ったルートの地図表示
- Gemini によるアクティビティごとの AI 分析と、週次のトレーニングレポート
- FTP（機能的作業閾値パワー）の更新提案と承認
- Stripe によるサブスクリプション課金（無料 / PRO）

## 画面

※ 開発中（2025年12月〜2026年1月）に、自分のトレーニングデータで撮った画面です。

| トレーニングログ | カレンダー |
|---|---|
| <img src="images/traiclimb/training-log.webp" alt="今月の統計・目標・ライドの一覧が並ぶトレーニングログの画面" width="420"> | <img src="images/traiclimb/calendar.webp" alt="日ごとのライドが並ぶカレンダーの画面。V はバーチャル、D はデュアルレコード" width="420"> |
| 今月の距離・時間・TSS・CTL と、週の目標をまとめて表示。 | ライドを日ごとに並べ、バーチャル（V）・レース（R）・デュアルレコード（D）を印で見分けられる。 |

| AI のコーチング | パワーゾーン・心拍ゾーン |
|---|---|
| <img src="images/traiclimb/ai-coach.webp" alt="AI がライドに点数を付け、目標達成率と予想タイムを出し、コメントを書いている画面" width="420"> | <img src="images/traiclimb/zones.webp" alt="パワーカーブと、パワーゾーン・心拍ゾーンごとの時間の分布" width="420"> |
| Gemini がライドを採点し、目標（富士ヒルのタイム）への達成率・予想タイムとコメントを返す。 | FTP と最大心拍数から、ゾーンごとに何分走ったかを出す。 |

## 技術スタック

| 分類 | 技術 |
|---|---|
| フロントエンド | Next.js 14（App Router）/ React 18 / TypeScript / Tailwind CSS / Chart.js / Leaflet |
| バックエンド | Next.js API Routes / Prisma / PostgreSQL / NextAuth（Amazon Cognito）/ Stripe |
| AI | Google Gemini API（利用回数の上限管理つき） |
| データ処理 | Python 3.11（fitparse / pandas / numpy / psycopg2）on AWS Lambda（コンテナイメージ） |
| インフラ | AWS（ECS・ALB・ECR・RDS・S3・SQS・SNS・Lambda・EventBridge Scheduler・CloudWatch Logs）/ CloudFormation / Docker |

## 構成図

```mermaid
flowchart LR
    user([利用者])

    subgraph aws[AWS ap-northeast-1]
        alb[ALB]
        subgraph ecs[ECS]
            next[Next.js<br/>画面 + API Routes]
        end
        cognito[Cognito]
        rds[(RDS<br/>PostgreSQL)]
        s3[(S3<br/>FIT / 解析結果 JSON)]
        sqs[[SQS]]
        parser[fit-parser<br/>Lambda / Python]
        sns[[SNS]]
        mmp[MMP 更新<br/>Lambda / Python]
        sched[EventBridge<br/>Scheduler]
        weekly[週次レポート<br/>Lambda / TypeScript]
    end

    gemini[Gemini API]
    stripe[Stripe]

    user --> alb --> next
    next <--> cognito
    next <--> rds
    next -. 署名付き URL を発行 .-> user
    user -- FIT を直接アップロード --> s3
    next --> gemini
    next <--> stripe

    s3 -- アップロード通知 --> sqs --> parser
    parser --> s3
    parser --> rds
    parser --> sns --> mmp --> rds

    sched -- 毎週月曜 --> weekly
    weekly --> rds
    weekly --> gemini
```

## FIT ファイルの処理の流れ

```mermaid
sequenceDiagram
    participant U as 利用者
    participant W as Next.js
    participant S as S3
    participant Q as SQS
    participant P as fit-parser Lambda
    participant D as RDS
    participant N as SNS
    participant M as MMP 更新 Lambda

    U->>W: アップロードを依頼
    W-->>U: 署名付き URL を発行
    U->>S: FIT ファイルを直接アップロード
    S->>Q: ObjectCreated イベント
    Q->>P: 起動
    P->>P: FIT を解析（NP・TSS・ゾーンなど）
    P->>S: 時系列データを JSON で保存（Athena 互換のパス）
    P->>D: アクティビティの概要を登録
    P->>N: 統計の更新を依頼
    N->>M: 起動
    M->>D: 直近 90 日のパワーカーブと統計を更新
```

## こだわったところ：時系列データを「見て分かる」形にする

FIT ファイルの中身は、1 秒ごとのパワー・心拍・速度・ケイデンス・標高・位置がずっと続く時系列データ。
業務の Web 開発ではまず触ることのない領域で、こういうサービスを自分で作らなければ向き合うことのなかったデータだった。
数字を並べるだけでは走りの中身は伝わらないので、グラフと地図で見せるところに一番こだわった。

```mermaid
flowchart LR
    fit[(FIT<br/>1 秒ごとの時系列)]
    time[時間軸のグラフ<br/>パワー・心拍・速度<br/>標高・ケイデンス]
    dist[距離軸のグラフ<br/>10 m ごとに補間]
    curve[パワーカーブ<br/>区間ごとの最大平均パワー]
    map[地図<br/>走ったルート]

    fit --> time
    fit --> dist
    fit --> curve
    time -- なぞると現在地を表示 --> map
    dist -- なぞると現在地を表示 --> map
    curve -- その区間をルート上で強調 --> map
```

- **時間軸と距離軸の 2 つのグラフ**
  パワー・心拍・速度・標高・ケイデンスを 1 枚に重ね、見たい指標だけを切り替えて表示できるようにした。
  時間で見るとインターバルの強度が、距離で見ると「坂のどこで垂れたか」が分かる。距離軸は、記録の間隔がまちまちなので 10 m ごとに線形補間して揃えた。

  <img src="images/traiclimb/map-chart.webp" alt="走ったルートの地図と、その下にパワー・心拍・標高を重ねた時間軸のグラフ" width="720">

- **パワーカーブ（最大平均パワー）**
  1 秒から数時間まで、区間ごとに出せた最大平均パワーを曲線にした。そのライドの曲線に、直近 4 週間のベストを薄く重ねるので、「どの長さで自己ベストに近かったか」が分かる。
  1 秒ごとのデータを区間の長さごとに走査するので計算が重く、解析の Lambda から切り出して別の Lambda で更新している。
- **グラフと地図をつなげた**
  グラフをなぞると、その瞬間にいた場所が地図の上に出る。パワーピークの区間を選ぶと、そのベストを出した区間が地図のルートと標高のグラフの上で強調される。
  「この 5 分のベストは、あの坂のここだった」が一目で分かるようにした。

  <img src="images/traiclimb/power-peak.webp" alt="標高のグラフで 10 分のベストを出した登りの区間が強調され、その下に区間ごとの最大パワーとパワーカーブが並ぶ画面" width="720">

- **重さとの戦い**
  数時間のライドだと数万点になり、最初は地図もグラフも重くて使えなかった。
  なぞるたびに React を再描画すると追いつかないので、地図のマーカーの移動は React を通さず Leaflet を直接動かすようにした。グラフのデータもキャッシュして、表示の切り替えで作り直さないようにした。
- **デュアルレコードの比較**
  同じライドを Zwift とサイコンで二重に記録した場合は、2 つの記録のグラフとパワーカーブを重ねて比べられるようにした。機材ごとのパワーの差が見える。
  パワーカーブは区間ごとに差を % で並べ、記録どうしの誤差（下の例では 0.8%）も出している。

  <img src="images/traiclimb/record-compare.webp" alt="親レコードと子レコードのパワーと心拍を時間軸で重ねたグラフ" width="720">

  <img src="images/traiclimb/powercurve-dual.webp" alt="このライド・デュアルレコード・4 週間のベストのパワーカーブを重ね、区間ごとの差を表にした画面" width="720">

## 設計で考えたこと

- **FITファイルがコンマ秒の連続線型データであるため、解析にCPUを使わざるを得なかった。**
  そのためユーザにはリアルタイムに同期処理をしているように見せつつ裏でS3にログをアップロードさせ、
  SQS -> Lambdaで非同期処理させた。処理が重いのと非同期にするためにSQSで　キューイングすることで失敗時の再処理を可能にした
  DLQに入ってもユーザには通知欄で解析失敗と連絡するためもう一回上げるか、と思わせる仕組みにした。
  ユーザ数が増え、実行量が多くなることを見据えた（スケール対応だけで最大2万UUには耐えられるようにした）

- **時系列データは S3、概要は RDS に分けて保存**
  1秒ごとのパワー・心拍のデータは量が多いのでS3にJSON で置き、一覧や検索に使う概要だけを RDS に入れた。
  S3のパスは `user_id=…/year=…/month=…/` の形にして、Athenaで集計できるようにした。
  個人運用なのでAWSにロッキングされても運用コストを下げて自動化することを優先した。
  また、json形式とデータの相性が良かったのでAthenaを選択した。
- **処理ごとに Lambda を分けて SNS でつなぐ**
  FITの解析と、パワーカーブ・統計の再計算を別のLambda にして、SNSで繋いだ。それぞれ単独で再実行やデプロイができる。
- **AI のコストを抑える仕組み**
  Gemini の利用回数をユーザーごと・プランごとに数えて上限を設けた。
  週次レポートは冪等にして（作成済みならスキップ）、カーソルを使って100人ずつ処理するようにした。
  運用費用にユーザ課金が追いつかないという状態は回避できる。
- **テスト環境のコスト削減**
  個人開発で財布が辛いので使わない時間はNAT GatewayなどをLambdaを自動停止し、起動と停止はスクリプトで切り替えた。
  S3 へのアクセスは無料の Gateway 型 VPC Endpoint を使った。
  CFnを使って毎回NAT GWを立ち上げるのでARNが毎回変わるが、コストがかかるより良かった。

## AI と一緒に進める開発の流れ（AI-DLC の考え方で、仕様書から起こす）

AWS が提唱する AI-DLC（AI-Driven Development Lifecycle）の「**AI が提案し、人が決め、決めたことを次の作業の文脈にする**」という考え方で進めた。
厳密な SDD（仕様駆動開発）のツールやフォーマットまでは使っていないが、**機能ごとに先に仕様書を書き、それを AI への指示としてコードを起こした**ので、やっていることは SDD にかなり近い。

```mermaid
flowchart LR
    me([自分<br/>決める人])
    spec[(仕様書<br/>機能ごとに 1 枚)]
    ai[AI<br/>実装]
    review[動かして確かめる<br/>懸念点を書き出す]
    archive[(docs/archive<br/>実装済みの仕様)]
    history[(作業履歴<br/>次の AI への引き継ぎ)]

    me -- やりたいこと --> ai
    ai -- 案・論点 --> me
    me -- 決めて書く --> spec
    spec -- 指示 --> ai
    ai -- コード --> review
    review -- 直す --> spec
    review -- 完了 --> archive
    archive -- 文脈 --> history
    history -- 次の作業の前提 --> ai
```

- **コードより先に仕様書を書いた**
  デュアルレコード（Zwift とサイコンで同じライドを二重に記録したもの）の判定や、FTP の自動検知と更新の承認フローなどは、先に Markdown の仕様書を 1 枚書いてから AI に実装させた。
  仕様書には、判定条件（開始時刻 ±15 分・平均パワーと心拍 ±10% など）・親子の決め方・データ構造（JSON・Prisma のスキーマ）・画面での見せ方まで書き、そのまま AI への指示として使った。
- **ルールのうち「守らせたいこと」を仕様に明記した**
  たとえば FTP の更新では「きっかけになったアクティビティの TSS は旧 FTP のまま下げない」「それより後のアクティビティは新 FTP で計算し直す」を、仕様の中で**厳守**として書いた。
  AI は自然な実装を選びがちなので、ユーザーの体験に関わるルールほど、先に言葉で固定しておく。
- **懸念点も文書にしてから決めた**
  Stripe の課金は、実装の前に懸念点（Webhook の公開・署名の検証・プランの切り替えなど）を AI に洗い出させて文書にし、対応を自分が決めてから実装に進んだ。
- **実装が終わった仕様は残し、次の文脈にする**
  実装が終わった仕様書は `docs/archive` に移し、「なぜこうなっているか」をあとから人も AI も追えるようにした。
  作業のまとまりごとに、作ったファイル・設計の判断・残課題を作業履歴にまとめ、Kiro（AWS の仕様駆動の AI IDE）やまっさらなセッションに引き継げるようにした。
- **人が決めるところは残す**
  判定のしきい値・課金のプラン・AI の利用回数の上限など、ユーザーやお金に関わる値は自分が決めた。AI には案と実装を任せ、決定は渡さない。

## 開発を止めた理由

- **大手との差別化が難しかった**
  個人開発の領域としてはブルーオーシャンだと思って始めた。ただ、FIT の解析・パワーカーブ・TSS といった機能は、すでに大手のトレーニング分析サービスがそろえている。
  個人開発の規模で、そこに AI のコーチングを足すだけでは、はっきりした差をつけるのが難しいと判断した。
- **汎用の AI の回答に、自分が満足できなかった**
  AI のコーチングは汎用のモデル（Gemini）に数値を渡して答えさせる仕組みで、言っていることは一般論として正しい。
  ただ、自分は競技としてかなりストイックにトレーニングしている側の人間で、その水準で欲しい具体的で踏み込んだ助言は、汎用の AI からは返ってこなかった。
  まず自分自身が使い続けたいと思えないサービスを、人に勧めることはできないと考えて、開発を止めた。

## 課題と今後の改善

本番に移る前に必要な改善として、次のものを洗い出していました。

- RDS を Private Subnet に移し、外部からの接続をなくす
- Lambda を VPC の外に出して RDS Proxy 経由で DB に接続する（VPC 内からの SNS 呼び出しがタイムアウトする問題への対応）
- DB の認証情報を Secrets Manager に移し、自動でローテーションする
- CloudWatch Alarms で Lambda や DB 接続のエラーを監視する
