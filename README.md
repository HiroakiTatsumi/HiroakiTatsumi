## 🚀 Projects

### TrAIClimb - [traiclimb.ai](https://traiclimb.ai/)
サイクリングのトレーニングを分析するサービス。FIT ファイルを解析し、AI がコーチングする。

**開発pending**

- **Frontend**: Next.js 14 / React 18 / TypeScript / Tailwind CSS / Chart.js / Leaflet
- **Backend**: Next.js API Routes / Prisma / PostgreSQL / NextAuth (Cognito) / Stripe / Gemini API
- **Data**: Python（fitparse / pandas）on AWS Lambda
- **Infra**: AWS（ECS・ALB・RDS・S3・Lambda・SNS）/ CloudFormation / Docker

[技術解説（構成図・設計の工夫）](projects/traiclimb.md)

### おやこ便利マップ - [oyakobenri.com](https://oyakobenri.com)
自治体のオープンデータを集めた、子連れ向けスポットの地図サイト。

- **Frontend**: React 19 / Vite 7 / TypeScript / Tailwind CSS v4 / MapLibre GL JS（SSR プリレンダリング）/ OpenFreeMap・国土地理院タイル
- **Batch**: Node.js 22 / TypeScript（tsx）/ csv-parse・iconv-lite・fflate / OpenStreetMap（osmium）/ 国土地理院 API
- **Data**: 自治体オープンデータ（CKAN API・CSV・XLSX）/ OpenStreetMap / 厚労省 医療情報ネット
- **Infra**: AWS（S3・CloudFront・CloudFront Functions・Route53・ACM・CodeBuild・SSM Parameter Store・IAM）/ GitHub Actions（OIDC）
- **AI・自動化**: Claude Code（GitHub Actions）/ Google Apps Script（家族からの依頼をスプレッドシートで受ける仕組み）
- **計測・収益**: Google Analytics 4 / Search Console / Google AdSense

[技術解説（構成図・設計の工夫）](projects/oyakobenri.md)

## Tech Stack
`TypeScript` `React` `Next.js` `Vite` `Tailwind CSS` `Python` `Prisma` `PostgreSQL` `AWS` `Docker` `GitHub Actions` `Node.js` `MapLibre` `OpenStreetMap` `Claude Code` `Google Apps Script`
