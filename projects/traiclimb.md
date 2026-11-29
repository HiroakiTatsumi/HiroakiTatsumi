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

## 課題と今後の改善

本番に移る前に必要な改善として、次のものを洗い出していました。

- RDS を Private Subnet に移し、外部からの接続をなくす
- Lambda を VPC の外に出して RDS Proxy 経由で DB に接続する（VPC 内からの SNS 呼び出しがタイムアウトする問題への対応）
- DB の認証情報を Secrets Manager に移し、自動でローテーションする
- CloudWatch Alarms で Lambda や DB 接続のエラーを監視する
