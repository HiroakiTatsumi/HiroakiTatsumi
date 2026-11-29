# おやこ便利マップ — 技術解説

> 子連れのお出かけに便利な場所（授乳室・おむつ替え・トイレ・公園・優待カードが使えるお店など）を 1 枚の地図にまとめたサービス。
> **https://oyakobenri.com/**
> ソースコードは非公開のため、ここでは設計と技術の選び方を紹介します。

## 技術スタック

| 分類 | 技術 |
|---|---|
| フロントエンド | React 19 / Vite 7 / TypeScript / Tailwind CSS v4 / MapLibre GL JS |
| SEO | ビルド時の SSR プリレンダリング（静的 HTML・JSON-LD・sitemap.xml） |
| データ生成バッチ | Node.js 22 / TypeScript（tsx）/ csv-parse・iconv-lite・fflate / osmium-tool |
| データソース | 自治体のオープンデータ（CKAN API・CSV・XLSX）/ OpenStreetMap / 国土地理院 住所検索 API / 国土数値情報 |
| インフラ | AWS（S3・CloudFront・CloudFront Functions・Route53・ACM・CodeBuild・SSM Parameter Store） |
| CI/CD | GitHub Actions（OIDC で AWS に接続）/ Docker |

## 構成図

```mermaid
flowchart LR
    subgraph sources[データソース]
        od[自治体の<br/>オープンデータ]
        osm[OpenStreetMap<br/>Geofabrik]
        gsi[国土地理院<br/>住所検索 API]
    end

    subgraph gha[GitHub Actions]
        monthly[Monthly batch<br/>毎月 2 日]
        deploy[Deploy production<br/>main へのマージ]
    end

    subgraph aws[AWS]
        cb[CodeBuild<br/>東京リージョン]
        data[(S3<br/>データ用)]
        site[(S3<br/>サイト用・非公開)]
        cf[CloudFront<br/>+ Functions]
        r53[Route53 / ACM]
    end

    user([利用者])

    monthly -- 起動 --> cb
    od --> cb
    osm --> cb
    gsi --> cb
    cb -- JSON・キャッシュ --> data
    cb -- 成功したら --> deploy
    data --> deploy
    deploy -- ビルドした静的ファイル --> site
    site -- OAC --> cf
    r53 --> cf
    cf --> user
```

## 設計で考えたこと

- **API サーバーを持たない静的サイトにした**
  データの更新は月に1 回で十分なので、バッチでJSONを作り、サイトはS3 + CloudFrontで配信している。
  サーバーの運用がなく、費用もほぼ配信の分だけで済むので個人開発ならこれしかないと思った。
  昨今AIによる攻撃があるので、薄利なサービスで極力サーバを運用したくなかった。
- **SEO のためにビルド時にプリレンダリング**
  地図アプリはJavaScriptで描画するため、そのままでは検索エンジンに内容が伝わりにくくなる。
  ビルド時にSSRで市区町村・カテゴリ・スポットごとの静的 HTML を書き出し、JSON-LDとsitemapも生成した。
  業務経験上、これなら競合が出てきてもSEOとAIアンサーエンジン最適化で負けないと思った。
- **データ量に合わせて読み込みを分ける**
  スポットのデータは市区町村ごとのファイルに分け、地図を拡大したときに表示範囲の分だけを読み込むようにした。
  広い範囲を表示しているときは、市区町村ごとの件数だけを表示することでクライアント処理を軽量化した。
  ネイティブアプリ並みに高速にピンを動かすことができるようになった。
- **月次バッチは国内の CodeBuild で動かす**
  埼玉県のオープンデータのサイトは海外の IP からのアクセスを 403 で断るため、GitHubのCIサーバーではなく泣く泣く東京リージョンのCodeBuild でバッチを動かした。
  GitHub Actions は起動と待機だけを担当し、成功したらそのまま本番のデプロイにつなげる。
- **自治体ごとに異なるデータ形式をアダプターで吸収**
  CKAN API・CSV（Shift-JIS）・XLSX・Web ページなど、自治体ごとに形式が違うため、取得と変換の処理をアダプターとして分けてた。
  行政ごとにフォーマットが違いすぎるが、ここはアウトプットのみ設計し、各自治体のデータIN情報はAIに統一させて力技で解決した。
  住所から座標への変換は差分をキャッシュし、途中で止まっても続きから再開できるようにした。
  毎回数十分フォーマットにインフラを拘束するので合理的に安価に済ませるため。
- **データの異常に気づける仕組み**
  前回より件数が大きく減ったときは更新を止め、失敗はWebhookでSlack通知するようにした。
  前の世代のデータも残しておき、問題があれば戻せるようにした。
  今後拡張するときはDataDogを検討している。
- **長期のアクセスキーを持たない**
  GitHub ActionsからAWSにはOIDCで一時的に入る。
  IAM ロールは `main` ブランチからの実行に限り、権限も必要なS3とCloudFrontだけにした。
  バッチで使う秘密の値は SSM Parameter Store に置いています。
  CloudFront配信なのでsubnetもIP制限もWAFもSG設計も不要だったのでシンプルにできて嬉しかった。

## 心がけていること

- 個人開発でもトレードオフスライダーと我々はなぜここにいるのか・ユーザーストーリーマッピング・ペルソナ・RACIくらいは作っておく。
  **UX > SEO > 収益（広告）** の順で判断する。地図の使いやすさを広告や SEO のために犠牲にしない
- AIにRACIを読ませて、担当分けすることで暴走させない。
- 子どもを抱えて片手で使う場面を想定し、タップ数を増やさない・情報を詰め込みすぎない
