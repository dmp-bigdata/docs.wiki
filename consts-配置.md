## consts type=query
表示此常量值是从查询中初始化，支持从数据库、ES中查询。

```json
{
  "params": [
    {
      "name": "bid",
      "required": true,
      "trim": true
    },
    {
      "name": "startTime",
      "required": true,
      "trim": true,
      "regex": "\\d{13}"
    }
  ],
  "cache": {
    "enable": true,
    "round": "m",
    "interval": 60000
  },
  "consts": [
    {
      "type": "query",
      "name": "month_bandwidth_time",
      "cases": [
        {
          "result": "aggs",
          "config": {
            "type": "es",
            "data": "{ \"size\": 0, \"aggs\": { \"inner\": { \"date_histogram\": { \"field\": \"log_time\", \"interval\": \"second\", \"time_zone\": \"Asia/Shanghai\", \"min_doc_count\": 1 }, \"aggs\": { \"bandWidth\": { \"sum\": { \"field\": \"max_bandwidth\" } } } }, \"max_bandWidth\": { \"max_bucket\": { \"buckets_path\": \"inner>bandWidth\" } } }, \"query\": { \"bool\": { \"must\": [ { \"term\": { \"log_type.keyword\": { \"value\": \"bandwidth_bid_result_dps\" } } }, { \"term\": { \"bid.keyword\": { \"value\": \"${bid}\" } } }, { \"range\": { \"log_time\": { \"gte\": \"${startTime}\", \"format\": \"epoch_millis\" } } } ] } } }",
            "uri": "cloud_platform_bandwidth_result_*/_search?filter_path=aggregations.max_bandWidth",
            "storage": "es-api",
            "filters": [
              {
                "type": "delete",
                "fields": [
                  "max_bandWidth"
                ]
              }
            ]
          }
        }
      ]
    }
  ],
  "cases": [
    {
      "config": {
        "type": "batch",
        "items": [
          {
            "name": "month_bandwidth_top5_game",
            "config": {
              "type": "es",
              "data": "{ \"size\": 5, \"sort\": [ { \"max_bandwidth\": { \"order\": \"desc\" } } ], \"query\": { \"bool\": { \"must\": [ { \"term\": { \"log_type.keyword\": \"bandwidth_bid_pkg_result_dps\" } }, { \"term\": { \"bid.keyword\": \"${bid}\" } }, { \"term\": { \"log_time\": { \"value\": \"${month_bandwidth_time}\" } } } ] } } }",
              "uri": "cloud_platform_bandwidth_*/_search",
              "storage": "es-api"
            }
          }
        ]
      }
    }
  ]
}
```