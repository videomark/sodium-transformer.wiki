## GeoIP に関するメモ

Web VideoMark では計測ユーザのプライバシー保護のため、計測者の IP アドレスはデータ受信時点で末尾削除を行っており、更にその末尾削除済み IP アドレスから GeoIP によって推定した国、地域 (都道府県レベルの粒度)、ISP だけを記録し、IP アドレスは完全削除したものをオープンデータとして公開しています。本ページはその GeoIP に関するメモです。

### 利用 GeoIP

2020/11 現在、[MaxMind の GeoIP](https://dev.maxmind.com/geoip/) を用いて国、地域、ISP の推定を行っています。あくまで推定であり、地域 (都道府県) に関しては外れることも多いです。GAE 実装に切り替わる際には国・地域の GeoIP は GAE が提供するものに切り替えることを検討しています。ISP 推定については GAE の GeoIP で対応していないため、継続して MaxMind GeoIP を利用予定です。

MaxMind GeoIP DB 更新履歴:
- 2019/02 Web VideoMark リリース
- 2020/11/12 更新

### ISP について

2020 年 1-10 月の計測で見られた ISP 名称リストとそのメモです。なお、ISP の推定はされますが ADSL/FTTH の区別などはされておらず GeoIP では判別できません。その辺りはブラウザの JavaScript レベルでは何も得られないため、サーバ側での MTU 計測などと組み合わせて識別する必要がありそうです。

| ISP 名称 (network.isp)                           | 計測数 | 補足 |
| ------------------------------------------------ | ------------ | ---- |
| Kddi Corporation                                 | 28924        | `au one net` に変更    |
| Open Computer Network                            | 18012        | 所謂 OCN、WebDINO Japan オフィス回線、2020/11/12 以降のデータでは恐らく `NTT` に |
| Softbank BB                                      | 14505        | `SoftBank Corp.`に変更    |
| Internet Multifeed Co.                           | 11565        |      |
| Sony Network Communications                      | 11061        | 2020/11/12 以降のデータでは `So-net` に変更 |
| K-Opticom Corporation                            | 8832         | 2019年からオプテージ (eo光) |
| Internet Initiative Japan                        | 6382         | IIJ |
| ARTERIA Networks Corporation                     | 5382         |      |
| VECTANT                                          | 4207         | ARTERIAのVECTANTブランド回線 |
| Research Organization of Information and Systems | 4079         | 情報・システム研究機構。NII他がまとめられていそう |
| NTT DOCOMO BUSINESS　　　　　                      | 2858         | NTT PC Communications から変更？ |
| Biglobe                                          | 2701         | `Nec Biglobe`が別途あることに注意 |
| The University of Electro-Communications         | 2466         | 電気通信大学 |
| iruma cable TV                                   | 2155         |      |
| Osaka University                                 | 1994         | 大阪大学 |
| QSC AG                                           | 1860         |      |
| @Home Network Japan                              | 1258         | J:COM |
| its communications                               | 1234         |      |
| NTT                                              | 1138         | ぷらら？ |
| Total Server Solutions, LLC                      | 1046         |      |
| NTT Communications Corporation                   | 973          | InfoSphere (法人向け)っぽい。`NTT PC Communications Inc.`  から変更？ |
| TOKAI                                            | 834          |      |
| unknown                                          | 786          |      |
| NTT America                                      | 678          |      |
| Microsoft Corporation                            | 555          |      |
| JPNE                                             | 418          |      |
| Iruma CATV co.                                   | 380          |      |
| au one net                                       | 378          |      |
| FPT Telecom Company                              | 374          |      |
| Keio University                                  | 355          | 慶應義塾大学。但し慶応でも `WIDE Project` になるケースがあるハズだが違いは未確認 |
| So-net                                           | 338          |      |
| Rakuten Mobile Network                           | 335          |      |
| EMA Inc                                          | 247          |      |
| Fujitsu Limited                                  | 232          | NIFTY はこれ？ |
| WIDE Project                                     | 188          | 学術ネットワーク |
| Fine Tech, s.r.o.                                | 184          |      |
| Hokuden Information System Service Co.,Ltd       | 173          |      |
| NTT Docomo,INC.                                  | 171          |      |
| Nec Biglobe                                      | 168          |      |
| Google Cloud                                     | 159          |      |
| Asahi Net                                        | 111          |      |
| Halliburton Company                              | 93           |      |
| J-Stream                                         | 77           |      |
| OCN Provided By NTT-Communications which is ISP  | 74           | `Open Computer Network` と別になっている謎のISP名称 |
| Vivo                                             | 54           |      |
| Viettel Group                                    | 51           |      |
| Google                                           | 45           |      |
| Jupiter Telecommunications Co.                   | 41           |      |
| Ntt Data Corporation                             | 38           |      |
| Ntt West Chugoku Corporation                     | 33           |      |

ISP 加入件数調査結果などと合わせて見ると Web VideoMark ユーザの分布は、企業ユーザであったり特定できなかったケースも多いとはいえ、かなり違う感じです。

参考: [ブロードバンド回線事業者の加入件数調査（2020年3月末時点](https://www.m2ri.jp/release/detail.html?id=424)
![](https://www.m2ri.jp/upload/news/424/51118215541d6a94d28cf0dc73468a83.png)

### MaxMind DB 更新履歴 / ISP 名変更履歴

Web VideoMark で利用している GeoIP DB の更新履歴と各更新時の変化についてのメモです。

- 2019/02/05
  - Web VideoMark プロジェクト公開時点の MaxMind DB を利用開始
- 2020/11/12
  - 最新の MaxMind DB に更新
  - `Sony Network Communications` ⇒ `So-net`
  - `Open Computer Network` ⇒ `NTT`
    - 以前から `NTT` だったものも僅かにあったので統合されてしまったようだが誤差程度
  - `NTT PC Communications,Inc.` ⇒ `NTT PC Communications`
    - `NTTPC Communications,Inc.` も僅かに観測されているが違いは謎。多分単なる DB 上の Typo
- 2021/08/03
  - 最新の MaxMind DB に更新
  - ISP 名称変更は未確認
- 2021/09/03 10:34 JST
  - 最新の MaxMind DB に更新
  - ISP 名称変更は未確認
- 2022/01/25 14:57 JST
  - 最新の MaxMind DB に更新
  - ISP 名称変更は未確認
- 2022/02/01 10:57 JST
  - 最新の MaxMind DB に更新
  - ISP 名称変更は未確認
- 2022/03/01 12:15 JST
  - 最新の MaxMind DB に更新
  - ISP 名称変更は未確認
- 2022/04/01 11:14 JST
  - 最新の MaxMind DB に更新
  - ISP 名称変更は未確認
- 2022/05/02 11:12 JST
  - 最新の MaxMind DB に更新
  - ISP 名称変更は未確認
- 2022/06/02 15:12 JST
  - 最新の MaxMind DB に更新
  - ISP 名称変更は未確認
- 2022/07/04 10:17 JST
  - 最新の MaxMind DB に更新
  - ISP 名称変更は未確認
- 2022/08/02 10:22 JST
  - 最新の MaxMind DB に更新
  - ISP 名称変更は未確認
- 2022/09/02 11:50 JST
  - 最新の MaxMind DB に更新
  - ISP 名称変更は未確認
- 2022/10/03 16:20 JST
  - 最新の MaxMind DB に更新
  - ISP 名称変更は未確認
- 2022/11/02 11:45 JST
  - 最新の MaxMind DB に更新
  - ISP 名称変更は未確認
- 2023/04/07 13:42 JST
  - 最新の MaxMind DB に更新
  - ISP 名称変更は未確認
- 2023/05/08 14:28 JST
  - 最新の MaxMind DB に更新
  - ISP 名称変更は未確認
- 2023/06/12 15:55 JST
  - 最新の MaxMind DB に更新
  - ISP 名称変更は未確認
- 2023/07/13 15:07 JST
  - 最新の MaxMind DB に更新
  - ISP 名称変更は未確認
- 2023/08/22 15:44 JST
  - 最新の MaxMind DB に更新
  - ISP 名称変更は未確認
- 2023/09/11 14:21 JST
  - 最新の MaxMind DB に更新
  - ISP 名称変更は未確認
- 2023/10/10 12:01 JST
  - 最新の MaxMind DB に更新
  - ISP 名称変更は未確認
- 2023/11/13 18:42 JST
  - 最新の MaxMind DB に更新
  - ISP 名称変更は未確認
- 2023/12/12 08:47 JST
  - 最新の MaxMind DB に更新
  - ISP 名称変更は未確認
- 2024/01/10 13:53 JST
  - 最新の MaxMind DB に更新
  - ISP 名称変更は未確認
- 2024/02/13 10:20 JST
  - 最新の MaxMind DB に更新
  - ISP 名称変更は未確認
- 2024/03/15 12:01 JST
  - 最新の MaxMind DB に更新
  - ISP 名称変更は未確認
- 2024/04/26 13:46 JST
  - 最新の MaxMind DB に更新
  - ISP 名称変更は未確認
- 2024/05/17 13:58 JST
  - 最新の MaxMind DB に更新
  - ISP 名称変更は未確認
- 2024/07/09 14:28 JST
  - 最新の MaxMind DB に更新
  - ISP 名称変更は未確認
- 2024/09/09 14:22 JST
  - 最新の MaxMind DB に更新
  - ISP 名称変更は未確認
- 2024/11/05 14:00 JST
  - 最新の MaxMind DB に更新
  - ISP 名称変更は未確認
- 2024/12/05 13:50 JST
  - 最新の MaxMind DB に更新
  - ISP 名称変更は未確認
- 2025/01/06 12:30 JST
  - 最新の MaxMind DBに更新
  - ISP名称変更は未確認
  - `So-net` と　`Sony Network Communications` とは別々に計測値があったので`Sony Network Communications` を追加した
- 2025/02/05 13:35 JST
  - 最新の MaxMind DBに更新
  - ISP名称変更は未確認
- 2025/03/05 11:20 JST
  - 最新の MaxMind DBに更新
  - `SoftBank BB` がISPリストにないため、`SoftBank Corp.` という表示になっているようです。
  - `Kddi Corporation` がISPリストにないため、 `au one net` という表示になっているようです。
  - `Japan Communication`が上位ISPリスト（last90days）の6番目に上がってきています。
- 2025/04/04 11:20 JST
  - 最新の MaxMind DBに更新
  - `SYNAPSE Co.` が上位ISPリスト（last90days）の4番目に上がってきています。
  - `Japan Communication` が上位ISPリスト（last90days）の5番目に上がってきています。
  - `OPTAGE Inc.` が上位ISPリスト（last90days）の13番目に上がってきています。
  - `its communications` が上位ISPリスト（last90days）に出てこなくなりました。
  - `Total Server Solutions, LLC` が上位ISPリスト（last90days）に出てこなくなりました。
- 2025/05/07 11:25 JST
  - 最新の MaxMind DBに更新
- 2025/06/05 11:34 JST
  - 最新の MaxMind DBに更新
- 2025/07/07 11:54 JST
  - 最新の MaxMind DBに更新
  - `NTT PC Communications` が上位ISPリスト（last90dys) に出てこなくなりました。
- 2025/08/05 13:53 JST
  - 最新の MaxMind DBに更新
  - `TOKAI` が上位ISPリスト（last90days)に出てこなくなりました。
- 2025/09/05 14:12 JST
  - 最新の MaxMind DBに更新
- 2025/10/05 11:53 JST
  - 最新の MaxMind DBに更新
  - `TOKAI` が上位ISPリスト(last90days)に再度出てきました。（17件)
- 2025/11/05 10:33 JST
  - 最新の MaxMind DBに更新
　- `NTT PC Communications` が上位ISPリスト(last 365days)で14件（前月17件)に減ってきました。
- 2025/12/05 10:15 JST
  - 最新の MaxMind DBに更新
  - `NTT PC Communications` が上位ISPリスト(last 365days)で10件（前月14件)に減ってきました。
  - `TOKAI` が上位ISPリスト(last90days)で増えてきました。（39件)
- 2026/01/05 11:30 JST
  - 最新の MaxMind DBに更新
  - `NTT PC Communications` が上位ISPリスト(last 365days)で0件（前月10件)に減ってきました。(`NTT DOCOMO BUSINESS` に変更と思われる）
- 2026/02/06 12:15 JST
  - 最新の MaxMind DBに更新
  - last 90 days では、1位にau one net (10,145件), 2位にNTT DOCOMO BUSINESS (6,445件）3位にAsahi Net (5,849件）となった
  - last 365 days では、1位、au one net(26,693件）, 2位SoftBank Corp.(18,480件), 3位K-Optiocom Corporation (11,692件）　NTT DOCOMO BUSINESS は5位（6,527件）
- 2026/03/05 11:20 JST
  -  最新の MaxMind DBに更新
  -   last 90 days では、1位にau one net (11,884件。件数増加), Asahi Net (6,100件↑）3位にNTT DOCOMO BUSINESS (5,520件↓）となった
  -   last 365 days では、1位、au one net(28565件。件数増加）, 2位SoftBank Corp.(17,614件), 3位K-Optiocom Corporation (12,905件）　NTT DOCOMO BUSINESS は5-> 4位（8,072件）
- 2026/04/06 16:00 JST
  -  最新の MaxMind DBに更新
  -   last 90 days では、1位にau one net (13,960件), 2 位にAsahi Net (5,574件）となった 前回2位にNTT DOCOMO BUSINESS は5位(6,445件-> 3,142件）
  -   last 365 days では、1位、au one net(31,384件）, 2位SoftBank Corp.(17,087件), 3位K-Optiocom Corporation (13,468件）　NTT DOCOMO BUSINESS は5位で変わらず（6,527件 -> 8,072件）
- 2026/05/07 11:30 JST
  - 最新の MaxMind DBに更新
  - last 90 days では、1位にau one net (13,843件), 2 位にK-Opticom  (4381) （前回はAsahi Net (5,574件））となった NTT DOCOMO BUSINESS は5位から12位(3142件-> 1,537件）
  - last 365 days では、1位、au one net(33,423件）, 2位SoftBank Corp.(16,536 件), 3位K-Optiocom Corporation (13,733件）　NTT DOCOMO BUSINESS は5位で変わらず（8,072件 -> 8,073件）


