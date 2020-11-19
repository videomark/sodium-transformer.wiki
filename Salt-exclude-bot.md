## 定点計測ボットなどの除外

Web VideoMark クライアントは通常、sodium.js が自動生成するセッション ID (デフォルトでは 1 ヶ月毎に更新、ユーザが手動で更新したり設定したりすることも可能) に UUID 形式の文字列を利用しています。Docker や自動計測端末などではそれを識別できるよう別の命名規則のセッション ID を付与しているため、セッション ID 形式が UUID であるかどうかの正規表現マッチで除外が可能です。

### 一般クライアント以外の計測の除外

```
[{$match: {
  'session.sodiumSessionId': {
    $regex: '^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$'
  }
}}]
```

### 一般クライアント以外を除外して計測数チャートを生成する例

![hourlyviewingcount](https://user-images.githubusercontent.com/188166/99656085-d3696b00-2a9f-11eb-9c0c-930c8f358cb0.png)

ボット計測を除外した 1 時間毎の計測数のチャートを生成するときのパイプラインは例えば次のようになります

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
          "$date": "2020-10-19T03:16:55Z"
        }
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
      "__alias_0": {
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
        },
        "date": {
          "$dayOfMonth": "$date"
        },
        "hours": {
          "$hour": "$date"
        }
      }
    }
  },
  {
    "$group": {
      "_id": {
        "__alias_0": "$__alias_0"
      },
      "__alias_1": {
        "$sum": {
          "$cond": [
            {
              "$ne": [
                {
                  "$type": "$date"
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
      "__alias_1": 1
    }
  },
  {
    "$project": {
      "x": "$__alias_0",
      "y": "$__alias_1",
      "_id": 0
    }
  },
  {
    "$sort": {
      "x.year": 1,
      "x.month": 1,
      "x.date": 1,
      "x.hours": 1
    }
  },
  {
    "$limit": 5000
  }
]
```