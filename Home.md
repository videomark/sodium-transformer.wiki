## Web VideoMark ログデータと Salt コレクション

Web VideoMark プロジェクトでは、Web VideoMark クライアント (拡張機能や専用ブラウザ） が動画配信サービス視聴時に sodium  スクリプト (sodium.js) を実行し、計測したデータを SodiumServer に送信し、そのログデータを sodium transformer にてプライバシー処理を行った上で sodium log および mongodb を用いた分析処理などがし易い collection データに変換した salt db の形で[オープンデータとして公開](https://vm.webdino.org/opendata)しています。

この Wiki ではその sodium log や salt db を扱う際の tips などを共有しています。

### Salt DB 検索用クエリ例

- [ボット計測などの除外](Salt:-exclude-bot)
- [IPv4/v6 の分離](Salt:-IPv4-v6)
- and
- more
- ...

### コードネームの由来:
- Sodium
  - Sodium = Na (Natrium) = Network Analysis
- Salt
  - Client (Cl = 塩素) に Sodium (Na = ナトリウム) を加えて 送られたデータを蓄積するものなので塩 = Salt (NaCl = 塩化ナトリウム)

