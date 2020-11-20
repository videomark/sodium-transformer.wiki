## 通信速度と応答時間の集計

Web VideoMark の計測クライアントスクリプト sodium.js では、動画再生中の動画配信 CDN からチャンクファイルをダウンローする際の HTTP リクエスト送信時刻と HTTP レスポンス受信時刻の差分から応答時間を、その際の平均ダウンロード速度から通信速度を計測しています。結果は video.playHistory.throughputHistory にその時刻 dlTime, 応答時間 rtt, 平均通信速度 throughput (1 つの HTTP セッションによるもので、ネットワーク帯域を使い切る計測ではない) をプロパティに持つオブジェクトの配列として格納されており、これを通信速度の計測結果として分析可能です。

最も単純な処理としては 1 視聴 (throughtputHistory 配列) 内の平均値を出し、それを更に一定時間枠内の計測に対して平均を取ることで平均通信速度・応答時間の推移を確認できます。

但し、動画視聴時間やチャンクファイルサイズなどは計測によって違いがあり、その結果 1 視聴当たりの計測回数は大きく異なり、計測時間/計測回数によらず一律同じ条件で計測間の平均を取るのは適切ではないかもしれない、視聴時間が短く 1-2 回しか計測していない場合はブレが大きい計測になるがそれを除外しないでいいのか、計測時刻についても video.playHistory.startTime ではなく video.playHistory.throughputHistory[].dlTIme の平均値を採用すべきではないか、特に再生中に一時停止するなどして視聴開始時刻と計測時刻が大きくずれている場合は問題にならないか、同一クライアントによる計測毎に平均を取ってから更にクライアント間の平均を取らないと、計測サンプル数 (視聴数) の多いクライアントの影響が大きいこと、などといった課題があります。より適切な処理を行って通信速度・応答時間の推移を算出してくれる方を募集しています。

なお、2020/11 現在、動画配信サービスサイトのページ読み込み直後のチャンクファイルダウンロードについては計測対象外となっています。YouTube など開いた瞬間に動画の冒頭部分を長めにダウンロードしますが、その部分は計測対象外となっています。計測サンプルが減るという意味では勿体ないですが、ページ読み込み直後は特に複数のサーバに対して複数のファイルを同時ダウンロードしているため、通信速度の計測としては適切ではないものを除外している状態です。これは計測した上で分析時に除外するのがより望ましいが現実装の制限事項です。

### 通信速度の日次推移

上記の通り、視聴中平均通信速度の日毎平均により、通信速度の日次推移グラフを生成するとこのようになります。

![daily-speed](https://user-images.githubusercontent.com/188166/99743726-9f329080-2b19-11eb-82d6-f4ed45ee7a02.png)

```
[
  {
    "$match": {
      "session.sodiumSessionId": {
        "$regex": "^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$"
      }
    }
  },
  {
    "$addFields": {
      "date": {
        "$toDate": "$video.playHistory.startTime"
      }
    }
  },
  {
    "$match": {
      "date": {
        "$gte": {
          "$date": "2019-12-31T15:00:00Z"
        },
        "$lt": {
          "$date": "2020-12-31T15:00:00Z"
        }
      }
    }
  },
  {
    "$addFields": {
      "__alias_0": {
        "$avg": "$video.playHistory.throughputHistory.throughput"
      }
    }
  },
  {
    "$addFields": {
      "date": {
        "$cond": {
          "if": {
            "$eq": [
              {
                "$type": "$date"
              },
              "date"
            ]
          },
          "then": "$date",
          "else": null
        }
      }
    }
  },
  {
    "$addFields": {
      "__alias_1": {
        "year": {
          "$year": {
            "date": "$date",
            "timezone": "Asia/Dili"
          }
        },
        "month": {
          "$subtract": [
            {
              "$month": {
                "date": "$date",
                "timezone": "Asia/Dili"
              }
            },
            1
          ]
        },
        "date": {
          "$dayOfMonth": {
            "date": "$date",
            "timezone": "Asia/Dili"
          }
        }
      }
    }
  },
  {
    "$group": {
      "_id": {
        "__alias_1": "$__alias_1"
      },
      "__alias_0": {
        "$avg": "$__alias_0"
      }
    }
  },
  {
    "$project": {
      "_id": 0,
      "__alias_1": "$_id.__alias_1",
      "__alias_0": 1
    }
  },
  {
    "$project": {
      "y": "$__alias_0",
      "x": "$__alias_1",
      "_id": 0
    }
  },
  {
    "$sort": {
      "x.year": 1,
      "x.month": 1,
      "x.date": 1
    }
  },
  {
    "$limit": 5000
  }
]
```
