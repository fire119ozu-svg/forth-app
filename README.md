# 株チャート分析（iPhone Safari向け）

`index.html` 1ファイルで動く米国株のチャート分析Webアプリです。

- チャート：TradingView Lightweight Charts（CDN）
- 株価データ：Twelve Data（おすすめ）または Polygon.io / Massive。APIキーは「設定」タブで入力（端末のlocalStorageに保存）
- APIキーなしで試すなら、取得先を「デモデータ」にしてください

## API回数の節約（キャッシュ）
- 取得した日足は銘柄ごとに端末へ保存します。週足は日足から作るので、追加の取得はありません
- 米国市場の取引終了後に取ったデータは、次の取引終了まで再取得しません
- 取引時間中は、設定した間隔（初期値1時間）が過ぎるまで再取得しません
- SPYのデータは全銘柄で共有します
- 取得に失敗したときは、古いキャッシュで表示を続けます

## GitHub Pagesで公開する
1. GitHubでこのリポジトリを開き、**Settings → Pages** を開く
2. 「Build and deployment」で Source を **Deploy from a branch** にする
3. Branch で `index.html` があるブランチ（例：`main`）と `/ (root)` を選んで **Save**
4. 1〜2分後、`https://<ユーザー名>.github.io/<リポジトリ名>/` で開けます
5. iPhoneのSafariで開き、共有ボタン →「ホーム画面に追加」

※ 売買を推奨するものではありません。最終判断はご自身で。
