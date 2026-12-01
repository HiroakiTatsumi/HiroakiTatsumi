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

## 開発フローとステージング

本番とは別に、ステージング（テスト環境）を持っている。データの置き場もサイトの置き場も本番と分けている。

```mermaid
flowchart LR
    feat[作業ブランチ<br/>feature/…] -- PR --> dev[develop]
    dev -- 手動で<br/>Deploy staging --> stg[ステージング<br/>データ用 S3・サイト用 S3<br/>どちらも本番と別]
    dev -- リリースの PR --> main[main]
    main -- 自動で<br/>Deploy production --> prod[本番<br/>oyakobenri.com]
    newdata[新しいデータの追加<br/>県・種類を増やすとき] -. 先にステージングの<br/>データ置き場へ .-> stg
    newdata -. 確かめてから .-> prod
    monthly[月次バッチ<br/>既存データの更新] -. 件数の確認を通ったら .-> prod
```

- **データとアプリを、本番の前にまとめて確かめられるようにした**
  バッチで自治体のデータを大量に作るので、件数の増減や座標・設備の読み違いは、画面に出してみないと気づきにくい。
  県やデータの種類を増やすときは、まずステージングのデータ置き場に入れる。ステージングは本番と別のデータ置き場からビルドするので、新しいデータを入れた状態の地図と静的ページを、本番に影響を出さずに確かめられる。
  毎月の既存データの更新は、件数の確認（大きく減ったら止める）を通ったものだけを本番に出す。
  画面の変更も同じ場所で確かめるので、「新しいデータ × 新しい画面」の組み合わせを、リリースの前にまとめてテストできる。
- **検索エンジンと一般の人には見せない**
  ステージングは特定の認証方法を通らないと 404 を返し、常に noindex を付け、robots.txt もすべて断る。
  canonical・sitemap もステージングの URL で作るので、本番の検索結果に混ざらない。
- **権限も本番と分けた**
  ステージング用の IAM ロールは `develop` からの実行だけを受け付け、触れるのもステージングの S3 と CloudFront だけ。
- **デプロイは手動にした**
  develop へのマージのたびには動かさず、確かめたいときに1回押す。GitHub Actions の無料枠を節約するため。
  機能の追加は develop に貯め、まとまったらリリースの PR で本番に出す。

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

## AI と一緒に進める開発の流れ（AI-DLC の考え方を取り入れて）

AWS が提唱する AI-DLC（AI-Driven Development Lifecycle）の「**AI が提案し、人が決め、決めたことを次の作業の文脈にする**」という考え方で回している。
人は自分 1 人。役割ごとに Claude Code のセッションを分け、自分は「決める」ことに集中する。

```mermaid
flowchart LR
    me([自分<br/>決める人])
    main[統合の Claude<br/>計画書・マージ・リリース]
    subgraph roles[担当ごとの Claude（git worktree を分ける）]
        map[地図の画面]
        lp[LP・静的ページ]
        seo[SEO]
        data[データ・バッチ]
        design[デザイン]
    end
    plan[(計画書<br/>docs/plans)]

    me -- やりたいこと --> main
    main -- 案・質問 --> me
    me -- 決める --> main
    main -- 書く --> plan
    plan -- 依頼 --> roles
    roles -- 案・PR --> me
    me -- OK --> roles
    roles -- PR --> main
    main -- develop → ステージング → main --> prod([本番])
```

- **AI が提案し、人が決める**
  機能の案・調査・選択肢は Claude が出し、自分は「提案どおりで」「これは見送り」と決めるだけにしている。
  担当の Claude どうしはメッセージでやり取りするが、**AI どうしの合意は承認として扱わない**。コミットや PR には、必ず自分の直接の OK を挟む。
- **役割を分けて、AI を暴走させない**
  地図・LP・SEO・データ・デザインと、全体をまとめる統合の役に Claude を分け、触ってよいファイルを担当ごとに決めている（RACI）。
  担当の外を変えたくなったら、統合の役か自分に相談させる。
- **機能ごとに計画書を 1 枚書く**
  新しい機能を始めるときは、「誰の何のため・やること／やらないこと・作業の単位と担当・決めた理由」を 1 枚にまとめ、担当への依頼はその計画書を指して出す。
  会話の中で決めた理由が埋もれず、あとから人も AI も追える。決まった仕様は docs/spec に移し、計画書は経緯として残す。
- **短い周期で回す**
  案から develop まで数時間。ステージングで確かめ、まとまったら 1 日に何度でも本番に出す。
- **AI が読む文脈を育てる**
  ルール（CLAUDE.md）・仕様（docs/spec）・計画書（docs/plans）・残課題（issues.md）を、AI が毎回読む前提で書いている。人のための文書が、そのまま AI の作業指示になる。

## 非エンジニアの家族が「欲しい機能」を頼める仕組み

家族（エンジニアではない）が Google フォームに「こういう機能が欲しい」と書くと、Claude が案を出し、実装し、画面のスクショを返す。
家族はスプレッドシートのチェックボックスで「案OK」「直してほしい」「承認」を返すだけで、GitHub もコードも見ない。
本番に出すかどうかだけは、これまでどおり自分がリリースの PR をマージして決める。

```mermaid
sequenceDiagram
    actor fam as 家族
    participant sheet as Google フォーム<br/>スプレッドシート<br/>（Apps Script）
    participant gh as GitHub<br/>Issue・PR
    participant gha as GitHub Actions<br/>＋ Claude Code
    actor me as 自分

    fam->>sheet: 依頼を書いて送る
    sheet->>gh: Issue を作り「依頼」ラベル
    gh->>gha: ラベルで起動
    gha->>gh: 案をコメント（コードは変えない）
    gh-->>sheet: 5分ごとに状態・案を書き戻す
    fam->>sheet: 「案OK」にチェック
    sheet->>gh: 【案OK】をコメント
    gh->>gha: コメントで起動
    gha->>gha: 実装 → 型チェック・ビルド・機密情報の検査
    gha->>gh: develop 向けの PR・画面のスクショ
    gh-->>sheet: 説明とスクショ（ドライブ）を書き戻す
    fam->>sheet: スクショを見て「承認」にチェック<br/>（直してほしければ書いて送る → 実装に戻る）
    sheet->>gh: 【承認】をコメント
    gha->>gh: PR を develop にマージ
    me->>gh: いつもどおりリリースの PR（develop → main）をマージ
    gh-->>sheet: 「本番に出ました」
```

| 部分 | 役割 |
|---|---|
| Google フォーム＋スプレッドシート（Apps Script） | フォームの送信を Issue に、チェックを Issue へのコメント（【案OK】【直し】【承認】）に変える。5分ごとに GitHub を見て、状態・案・説明・スクショのリンクを書き戻す |
| GitHub Actions | Issue のラベル・コメントで動く。案 → 実装 → PR → develop へのマージまでを、決まった手順で行う |
| Claude Code（Actions の中で毎回まっさらに起動） | 案と実装だけを担当。リポジトリのルール（CLAUDE.md）と、依頼用の手順書を読んで動く |

### 実際の画面：依頼してから確認するまで

家族がやるのは「書いて送る」「チェックを付ける」「スクショを見る」の3つだけ。コードも GitHub も開かない。
それでも、案の相談・実装・テスト・PR までが進み、変更が develop に入る。**ほら、誰でも開発できるでしょう**、という仕組み。

**1. Google フォームに、欲しいことを1行書いて送る**

<img src="images/oyakobenri/request-1-form.png" alt="Google フォームの依頼の画面" width="480">

**2. 数分で、スプレッドシートに Claude の案が届く。よければ「案OK」にチェック**

やること・変わる画面・やらないこと・確かめたいことを、専門用語を使わずに返してくる。

<img src="images/oyakobenri/request-2-plan.png" alt="スプレッドシートに Claude の案が出て、案OK にチェックした画面" width="720">

**3. 実装が終わると、変更の説明とスクショのリンクが届く**

<img src="images/oyakobenri/request-3-done.png" alt="スプレッドシートに変更の説明とスクショのリンクが出た画面" width="480">

**4. スマホと PC のスクショを見て、よければ「承認」にチェック**

直してほしければ一言書いて送るだけで、Claude が直して撮り直す。

<img src="images/oyakobenri/request-4-screens.png" alt="Google ドライブに届いたスマホ幅と PC 幅のスクショ" width="480">

- **家族が触るのはスプレッドシートだけにした**
  GitHub のアカウントも、PR の読み方も要らない。Claude には「専門用語を使わず、見える変化で書く」ことを手順書で決めている。
  依頼の状態は Issue のラベルで持ち、スプレッドシートには平易な言葉に直して出す。
- **Claude には鍵を渡さない**
  Claude ができるのは、ファイルの読み書きと型チェック・ビルドだけ。push・PR・マージ・S3 は Actions の決まった手順が行う。
  スクショ用のデータを読む AWS の一時的な鍵も、Claude が動く間は空にしている。
  仕組み自体・インフラ・バッチのファイルが変わっていたら、そこで止める。
- **動くのはオーナーの操作が起点のときだけ**
  Actions は、オーナーのアカウントの操作（＝スプレッドシートに置いた鍵）のときだけ動く。鍵はこのリポジトリの Issue の読み書きに絞った fine-grained token。
- **人が決めるところは残す**
  新しいデータの取り込みは、ライセンスの判断が要るので、Claude は調べて案を出すところまで。取り込むかは自分が決める。
  家族の承認で入るのは develop（テスト環境）まで。本番は自分のリリースで出す。
- **費用は月額のプランの中**
  Claude はサブスクリプションの認証で動かしていて、API の従量課金にはならない。Actions は非公開リポジトリの無料枠で、1件あたり数十分。

## 心がけていること

- 個人開発でもトレードオフスライダーと我々はなぜここにいるのか・ユーザーストーリーマッピング・ペルソナ・RACIくらいは作っておく。
  **UX > SEO > 収益（広告）** の順で判断する。地図の使いやすさを広告や SEO のために犠牲にしない
- AIにRACIを読ませて、担当分けすることで暴走させない。
- 子どもを抱えて片手で使う場面を想定し、タップ数を増やさない・情報を詰め込みすぎない
