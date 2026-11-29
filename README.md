# 作成したものなど

## TraiClimb

LLMを利用したスポーツトレーニングサポートツール

開発停止中。 

  ## バックエンド（Next.js の API Routes）
  
  - **API**：`app/api/*` に約30本のエンドポイント（activities、power-data、ai-activity-analysis、webhook など）
  - **認証**：NextAuth v4 ＋ AWS Cognito Provider（`app/api/auth/[...nextauth]/route.ts`）。`middleware.ts` でルートを保護
  - **ORM / DB**：Prisma 5 ＋ PostgreSQL（RDS PostgreSQL 17.6）。スキーマは `prisma/schema.prisma`
  - **決済**：Stripe（`lib/stripe.ts`、checkout / webhook API）
  - **ストレージ**：AWS S3（`@aws-sdk/client-s3` と署名付き URL、`lib/s3-helper.ts`）
  - **AI**：Google Gemini（`@google/generative-ai`、gemini-2.5-flash など）。利用回数の制限は `lib/aiUsageLimit.ts`
    
  ## データ処理（Python / Lambda）
    
  - **fit-parser-lambda**（`lambda/fit-parser-lambda`、Python 3.11、コンテナイメージ）
    - FIT ファイルの解析（fitparse / pandas / numpy）
    - DB への登録（psycopg2）
    - デュアルレコードの検出
    - 処理後に SNS へ通知
  - **user-info-update-mmp-lambda**（`lambda/user-info-update-mmp-lambda`）
    - SNS から呼ばれ、MMP（最大平均パワー）とユーザー統計を更新
  - **weekly-report**（`lambda/weekly-report`、TypeScript）
    - Prisma ＋ Gemini で週次レポートを生成
  - **分析スクリプト**（ルート直下）
    - TSS やパワーカーブ（4週間）の計算、FIT のデコード（`calculate_*.py`、`decode_fit.py`）
  - **バッチ**（`batch/`）
    - intervals.icu からアクティビティを取り込む
  
  ## インフラ / デプロイ（AWS）
    
  - **IaC**：CloudFormation（`infra/traiclimb-test.yaml`、`infra/traiclimb-cost-reduced.yaml`）
  - **実行基盤**：ECS（`ecs-task-definition.json`）＋ ALB ＋ ECR（`deploy-ecr.sh`）
  - **AWS サービス**
    - RDS（PostgreSQL 17.6）
    - Lambda（Python 3.11、コンテナイメージ形式）
    - S3（FIT / JSON の保存）
    - SNS（Lambda 間の連携）
    - Cognito（認証）
    - VPC Endpoint / Security Group
    - CloudWatch Logs
    - CloudFront（`NEXT_PUBLIC_CLOUD_FRONT_DOMAIN`）
  - **コスト対策**：`scripts/` にテスト環境の自動起動・停止の仕組み（`start-traiclimb-test.sh`、`stop-traiclimb-test.sh`、auto-stop Lambda）
  - **コンテナ**：Docker マルチステージビルド（node:20-slim）＋ docker-compose
## 全体の流れ

```
ブラウザ
  └─ Next.js (ECS + ALB)
        ├─ Cognito        … 認証
        ├─ RDS PostgreSQL … Prisma 経由
        ├─ S3             … FIT / JSON
        ├─ Gemini         … AI分析
        └─ Stripe         … 課金

FIT アップロード
  → S3
  → fit-parser Lambda（解析して DB 登録）
  → SNS
  → MMP更新 Lambda（ユーザー統計更新）
```






## おやこ便利マップ
僕は子育て中のエンジニアです。

県が提供する子育て優待サイトが使いづらすぎたのと、

お出かけする時に「授乳室どこ？」「トイレは？」「この店、優待カード使える？」と困った経験から、地図のサービスを個人で作りました。


**https://oyakobenri.com/**

子連れのお出かけに便利な場所を、1枚の地図にまとめたサービスです。

- 授乳室・おむつ替え（赤ちゃんの駅）
- トイレ（おむつ替え台・バリアフリー）
- 公園（遊具・水遊び）
- 子育て支援の優待カードが使えるお店
- 子ども椅子のあるファミレス

外出先で片手でも使えるようにタップ数を少なく、スマホの画面で見やすい作りにしています。
データは自治体のオープンデータと OpenStreetMap を使い、毎月自動で更新しています。

 [Instagram](https://www.instagram.com/oyakobenri/) ・  [𝕏 @oyakobenri](https://x.com/oyakobenri)


## フロントエンド（web/）

- **フレームワーク**：React 19 ＋ Vite 7（SSR でビルド時にプリレンダリング）
- **言語**：TypeScript 5.9
- **スタイリング**：Tailwind CSS v4（`@tailwindcss/vite`）
- **地図**：MapLibre GL JS（OpenFreeMap のスタイル、国土地理院の淡色地図タイル）
- **SEO**：`web/scripts/prerender.ts` で静的 HTML・JSON-LD・sitemap.xml・robots.txt を生成
- **その他**：Google AdSense・Google アナリティクス（gtag）、通報は Google フォーム、保存したスポットは localStorage

## バックエンド（API サーバーなし・データ生成バッチ）

- **batch/**：Node.js 22 ＋ TypeScript（tsx で実行）
  - 自治体のオープンデータ（埼玉・東京・神奈川・横浜・岐阜・BODIK など）を CKAN API や CSV / XLSX から取得
  - csv-parse / iconv-lite（Shift-JIS）/ fflate（zip・xlsx の展開）/ yaml
  - 住所から座標への変換は国土地理院の住所検索 API（差分キャッシュあり）
  - 駅データは国土数値情報
  - OpenStreetMap（Geofabrik の日本全体のファイル ＋ osmium-tool）で補完辞書・ファミレス休憩・子連れ向けトイレを作成
  - 件数の異常チェックと Webhook への失敗通知
- **shared/**：batch と web で共有する型と検索用の正規化処理
- **config/**：`map_config.yml`（データソース・レイヤー）、`areas.yml`、`site.yml` など
- **出力**：スポットとエリアの JSON（`shared-data/public/data/...`）

## インフラ / デプロイ（AWS ＋ GitHub Actions）

- **配信**：S3（非公開）＋ CloudFront（OAC）。CloudFront Functions で www からのリダイレクトや末尾 `/` を整える
- **ドメイン・証明書**：Route53 ＋ ACM（us-east-1）
- **データ置き場**：S3（`oyakobenri-data`。バージョン管理あり、生成物・キャッシュ・ログを保存）
- **月次バッチ**：GitHub Actions（毎月2日）→ CodeBuild（東京リージョン）で `npm run monthly`
  - 埼玉県のオープンデータは海外の IP から取得できないため、GitHub のサーバーではなく国内の CodeBuild で動かす
- **CI/CD**：GitHub Actions
  - `main` へのマージで本番にデプロイ（型チェック → ビルド → S3 に上げて CloudFront のキャッシュを削除）
  - ステージング環境へは手動でデプロイ（`develop` から）
- **認証・秘密情報**：GitHub OIDC で IAM ロールに一時的に入る（長期のアクセスキーなし）。秘密の値は SSM Parameter Store
- **ローカル**：Docker（node:22-slim ＋ osmium-tool）＋ docker-compose

## 全体の流れ

```
自治体オープンデータ / OSM / 国土地理院
  → 月次バッチ（CodeBuild）
  → S3 oyakobenri-data（JSON）
  → GitHub Actions でビルド（プリレンダリング）
  → S3 oyakobenri-site
  → CloudFront ＋ Route53
  → 利用者（oyakobenri.com）
```
