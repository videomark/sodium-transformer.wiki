## クライアント ISP の識別

Web VideoMark では SodiumServer に送信してくるリモートアドレスから 2020/11 現在 MaxMind GeoIP を用いて国や都道府県などの地域、ISP の推定を行っています。これらは network.clentLocation.country, network.clentLocation.subdivition, network.isp に記録されているため、これらでグループ化することで地域や ISP 別の集計が可能です。

但し、あくまでも IP アドレスからの推定ですので、その精度は GeoIP DB の精度に依存していますし、ISP 名についてはサービス名称・ブランドの変更や買収などに伴い MaxMind DB 上での定義ラベルも更新されることがあり、連続的なデータとして分析する上では注意が必要です。

なお、国や都道府県などの地域の推定は GAE ベースの構成に切り替わるタイミングで国と地域の推定は Google GeoIP によるものに変更予定です。

### 一部 ISP を指定した ISP 別速度推移

自動計測などを除外、週次計測数を ISP 別に集計するサンプル。Mongo Chart であれば単に Encode の Series に network.isp を指定し、Filter で video.playHistory.startTime を日付に変換したフィールド、network.isp で任意のモノをチェックすれば済む。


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
    "$addFields": {
      "weekNumber": {
        "$add": [
          {
            "$week": {
              "timezone": "Asia/Tokyo",
              "date": "$date"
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
      },
      "network.isp": {
        "$in": [
          "ARTERIA Networks Corporation",
          "Asahi Net",
          "Biglobe",
          "Internet Initiative Japan",
          "Internet Multifeed Co.",
          "Kddi Corporation",
          "Open Computer Network",
          "Research Organization of Information and Systems",
          "Softbank BB",
          "Sony Network Communications",
          "The University of Electro-Communications"
        ]
      }
    }
  },
  {
    "$group": {
      "_id": {
        "__alias_0": "$weekNumber",
        "__alias_1": "$network.isp"
      },
      "__alias_2": {
        "$sum": {
          "$cond": [
            {
              "$ne": [
                {
                  "$type": "$id"
                },
                "missing"
              ]
            },
            1,
            0
          ]
        }
      }
    }
  },
  {
    "$project": {
      "_id": 0,
      "__alias_0": "$_id.__alias_0",
      "__alias_1": "$_id.__alias_1",
      "__alias_2": 1
    }
  },
  {
    "$project": {
      "y": "$__alias_2",
      "x": "$__alias_0",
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