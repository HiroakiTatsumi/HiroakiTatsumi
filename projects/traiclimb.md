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
