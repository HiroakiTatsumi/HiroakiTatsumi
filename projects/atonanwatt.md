# あと何ワット — 技術解説

> ヒルクライムのレース（富士ヒル・ハルヒル）で、目標のタイムまで「あと何ワット・あと何 kg」かを秒単位で出すタイム予想シミュレーター。
> **https://atonanwatt.com/**
> ソースコードは非公開のため、ここでは設計と技術の選び方を紹介します。

## 技術スタック

| 分類 | 技術 |
|---|---|
| フロントエンド | TypeScript / Vite（フレームワークなし）/ Vitest |
| SEO | Vite の自作プラグイン（ページごとの head・JSON-LD・sitemap.xml・robots.txt）/ CloudFront Functions で .html なしの URL にそろえる |
| データ・素材の生成 | Python（作者の本番の FIT からコースの断面を作る・使う文字だけのフォントを作る）/ Node.js |
| インフラ | AWS（S3・CloudFront・CloudFront Functions・WAF・ACM・Route 53・Budgets）/ CloudFormation |
| CI/CD | GitHub Actions（PR でテストとビルド、main へのマージで公開。OIDC で AWS に接続） |
| 計測・収益 | Google Analytics 4 / Search Console / Google AdSense（準備中） |

## アーキテクチャ

**計算も、記録の読み込みも、友だちとの勝負も、すべてブラウザの中で完結する静的サイト。**
実行時の API サーバー・データベースは無く、入れたパワーや体重はサーバーに送らない（本人が選んだときの協力の送信を除く）。

```mermaid
flowchart LR
    subgraph build[ビルドのとき]
        fit[作者の本番の FIT] --> py[Python<br/>コースの断面<br/>100m ごと]
        py --> json[course.json]
        txt[HTML・TS の文字] --> font[Python<br/>使う文字だけの<br/>フォント]
        json --> vite[Vite ビルド<br/>＋ SEO プラグイン]
        font --> vite
    end

    subgraph browser[利用者のブラウザ]
        sim[計算モデル<br/>区間ごとの速度<br/>必要パワーの逆算]
        ufit[自分の FIT を読む<br/>ファイルは送らない]
        ls[(localStorage<br/>入力・自分用の補正)]
        race[勝負のリンク<br/>中身は URL だけ]
    end

    vite --> cdn[S3 + CloudFront] --> sim
    ufit --> sim
    sim <--> ls
    sim --> race
    race -- 共有で送る --> friend([友だちのブラウザ])
```

- **計算モデルをブラウザで動かす**
  コースを 100m ごとの区間に分け、勾配・空気抵抗・転がり抵抗・集団の効果から区間ごとの速度を求める。
  目標のタイムから逆算して、必要なパワー・体重を出す。
  モデルは作者の本番の記録（富士ヒル 4 回・ハルヒル 3 回）で答え合わせしている。
- **FIT ファイルもブラウザの中で読む**
  サイコンの記録（FIT）は、自前の最小限のパーサーで 1 秒ごとの記録だけを読む。
  ファイルそのものはどこにも送らない。
- **サーバーを持たずに「勝負」を送れるようにした**
  自分のタイムや走りを URL の中に詰めて送る。
  受け取った人は自分の走りを足して送り返せる。
  リンクの中身がすべてなので、保存もアカウントも要らない。

## 構成図

```mermaid
flowchart LR
    subgraph dev[開発]
        pr[作業ブランチ → develop<br/>PR]
        rel[develop → main<br/>リリースの PR]
    end

    subgraph gha[GitHub Actions]
        ci[CI<br/>テスト・ビルド]
        deploy[Deploy<br/>テスト・ビルド・公開]
    end

    subgraph aws[AWS]
        role[IAM ロール<br/>main からだけ受ける]
        s3[(S3<br/>非公開)]
        cf[CloudFront<br/>+ Functions + WAF]
        r53[Route 53 / ACM]
        budget[Budgets<br/>料金の見張り]
    end

    user([利用者])
    ga[GA4・Search Console]

    pr --> ci
    rel --> deploy
    deploy -- OIDC --> role
    role --> s3
    deploy -- キャッシュを消す --> cf
    s3 -- OAC --> cf
    r53 --> cf
    cf --> user
    user -.-> ga
```

- **長く使うアクセスキーを置かない**
  GitHub Actions は OIDC で一時的な認証を借りる。
  ロールは main ブランチからの実行だけを受け付ける。
- **配信の土台と中身を分けた**
  S3・CloudFront・証明書・DNS・予算の通知は CloudFormation で書き、手元から更新する。
  ふだんの公開（中身の差し替えとキャッシュの削除）だけを GitHub Actions に任せている。
- **料金の膨らみに備える**
  CloudFront の定額プランで WAF を付け、AWS Budgets で月の料金の実績と予測をメールで見張る。

## 設計で考えたこと

- **入れた値をサーバーに送らない**
  体重やパワーは、人によっては知られたくない数字。
  計算をブラウザで完結させ、「入れた値は送らない」と約束できる形にした。
  個人の情報を集めて預かると、漏らさないための管理や、消してほしいと言われたときの対応など、運営者として負う責任が大きくなる。
  個人開発でその責任を負わなくて済むよう、集めるものを最低限にした。
  予測の改善に協力してもらう機能だけは、本人が選んだときに補正に使う数字を送る。
  そこでも名前・IP アドレス・FIT ファイルは持たない。
  アクセス解析（GA4）でも、URL のクエリに入る値は管理画面で伏せ、イベントには名前・パワー・体重・タイムを入れない決まりにしている。
- **フレームワークを使わない**
  画面はシミュレーターと数枚の解説ページだけなので、TypeScript と Vite だけで作った。
  読み込む JavaScript を小さくし、スマホでもすぐ動くようにした。
- **フォントは使う文字だけにした**
  日本語の Web フォントはそのままだと CSS だけで約 190KB（gzip）、ファイルは 60 個になる。
  HTML と TypeScript に書いた文字だけを集めて書体ごとに 1 ファイルにした。
  文字を増やしてフォントを作り直し忘れると、テストが落ちるようにしている。
- **検索から来る人の入口を、調べたいことごとに分けた**
  「プラチナは何ワット？」には体重別の必要パワー早見表、「通過タイム」にはペース表、「勾配」にはコースの断面図と、検索の目的ごとにページを用意した。
  ページごとの title・説明文・構造化データ（JSON-LD）・sitemap は、Vite の自作プラグインでビルドのときに書き出す。
