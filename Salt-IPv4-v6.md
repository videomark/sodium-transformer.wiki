## IPv4/v6 計測の識別

現在、`network.clientIp` として記録しているクライアント IP アドレスは sodium.js から GCE の SodiumServer のフロントに計測データを受信した時のリモート IP アドレスになります。しかし GCE が IPv4 しか持たせられないでいるため、クライアントが実際に IPv4/v6 いずれの環境にあるか、動画配信サーバといずれで通信しているかは `network.clientIp` からは判別できないことに注意が必要です。

一方、`network.serverIP` はブラウザが動画配信サイト (youtube.com など) にアクセスした際のサーバ IP アドレスをブラウザ側で記録したものであり、こちらはクライアント環境に合わせて IPv4/v6 いずれかのアドレスが記録されます。また、動画配信サイトと IPv6 で接続していながら CDN には IPｖ4 で接続するという組み合わせは (動画配信サービス側の校正次第ではあり得るが) 今のところ見つかっていないため、`network.serverIP` が IPv4/v6 いずれであるかによって、CDN サーバとの通信も IPv4/v6 いずれであるかが推定されます。

従って、次のように `network.serverIP` を正規表現マッチすることで IPv4/v6 の計測を絞り込み可能です。なお、2020/02 頃以前のクライアントでは `network.serverIP` の記録・送信を行っていないため、それ以前のクライアントによる計測データでは分類不可能です。

### IPv4 で絞り込み:
```
[{$match: {
  "network.serverIp":{
    $regex:"^((25[0-5]|(2[0-4]|1{0,1}[0-9]){0,1}[0-9])\.){3,3}(25[0-5]|(2[0-4]|1{0,1}[0-9]){0,1}[0-9])$"
  }
}}]
```

### IPv6 で絞り込み:

[調べてすぐに出てくる IPv6 正規表現](https://python5.com/q/rfqwiiqv) 例では IPv6 アドレスの末尾と冒頭に `[` と `]` が入るケースは想定されていませんが、実際の計測環境では少数ですがそのような場合があることには注意してください。

```
[{$match: {
  "network.serverIp":{
    $regex:"(([0-9a-fA-F]{1,4}:){7,7}[0-9a-fA-F]{1,4}|([0-9a-fA-F]{1,4}:){1,7}:|([0-9a-fA-F]{1,4}:){1,6}:[0-9a-fA-F]{1,4}|([0-9a-fA-F]{1,4}:){1,5}(:[0-9a-fA-F]{1,4}){1,2}|([0-9a-fA-F]{1,4}:){1,4}(:[0-9a-fA-F]{1,4}){1,3}|([0-9a-fA-F]{1,4}:){1,3}(:[0-9a-fA-F]{1,4}){1,4}|([0-9a-fA-F]{1,4}:){1,2}(:[0-9a-fA-F]{1,4}){1,5}|[0-9a-fA-F]{1,4}:((:[0-9a-fA-F]{1,4}){1,6})|:((:[0-9a-fA-F]{1,4}){1,7}|:)|fe80:(:[0-9a-fA-F]{0,4}){0,4}%[0-9a-zA-Z]{1,}|::(ffff(:0{1,4}){0,1}:){0,1}((25[0-5]|(2[0-4]|1{0,1}[0-9]){0,1}[0-9])\.){3,3}(25[0-5]|(2[0-4]|1{0,1}[0-9]){0,1}[0-9])|([0-9a-fA-F]{1,4}:){1,4}:((25[0-5]|(2[0-4]|1{0,1}[0-9]){0,1}[0-9])\.){3,3}(25[0-5]|(2[0-4]|1{0,1}[0-9]){0,1}[0-9]))"
  }
}}]
```

### IPv4/v6 通信速度の週次推移

例えば IPv4 の通信速度を月別にグループ化した上で週単位での平均を取るとこんな感じです。

![image](https://user-images.githubusercontent.com/188166/99743955-1831e800-2b1a-11eb-80f4-0204ebd6fc87.png)

```
[
  {
    "$match": {
      "network.serverIp": {
        "$regex": "^((25[0-5]|(2[0-4]|1{0,1}[0-9]){0,1}[0-9]).){3,3}(25[0-5]|(2[0-4]|1{0,1}[0-9]){0,1}[0-9])$"
      },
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
    "$addFields": {
      "weekNumber": {
        "$add": [
          {
            "$week": {
              "date": "$date",
              "timezone": "Asia/Tokyo"
            }
          },
          1
        ]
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
          "$year": "$date"
        },
        "month": {
          "$subtract": [
            {
              "$month": "$date"
            },
            1
          ]
        }
      }
    }
  },
  {
    "$group": {
      "_id": {
        "__alias_2": "$weekNumber",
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
      "__alias_2": "$_id.__alias_2",
      "__alias_1": "$_id.__alias_1",
      "__alias_0": 1
    }
  },
  {
    "$project": {
      "y": "$__alias_0",
      "x": "$__alias_2",
      "color": "$__alias_1",
      "_id": 0
    }
  },
  {
    "$group": {
      "_id": {
        "x": "$x"
      },
      "__grouped_docs": {
        "$push": "$$ROOT"
      }
    }
  },
  {
    "$sort": {
      "_id.x": 1
    }
  },
  {
    "$unwind": "$__grouped_docs"
  },
  {
    "$replaceRoot": {
      "newRoot": "$__grouped_docs"
    }
  },
  {
    "$limit": 5000
  }
]
```