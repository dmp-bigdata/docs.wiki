## filter type=delete
表述针对查询结果删除指定字段。
配置参数：
type、fields
```json
{
  "params": [
    {
      "name": "statMonth",
      "required": true,
      "trim": true,
      "regex": "\\d{6}"
    },
    {
      "name": "bid",
      "required": true,
      "trim": true
    },
    {
      "name": "gameName",
      "required": false,
      "trim": true
    }
  ],
  "cache": {
    "enable": true,
    "round": "d",
    "interval": 86400000
  },
  "cases": [
    {
      "config": {
        "type": "batch",
        "items": [
          {
            "name": "history_business_data",
            "result": "hits",
            "config": {
              "type": "es",
              "data": "{ \"size\": 31, \"_source\": [\"log_time\",\"uid_count_100122\",\"uid_count_12045\",\"trans_rate_uid\",\"cid_count_100122\",\"cid_count_12045\",\"trans_rate_cid\",\"avg_user_play_time_uid\",\"avg_cloud_play_time_cid\",\"avg_start_time\",\"total_cloud_play_time\"], \"sort\": [ { \"log_time\": { \"order\": \"asc\" } } ], \"query\": { \"bool\": { \"must\": [ { \"term\": { \"access_key_id\": { \"value\": \"${bid}\" } } }, { \"range\": { \"log_time\": { \"format\": \"yyyyMMdd'T'HHmmss.SSSZ\", \"gte\": \"${statMonth}01T000000.000+0800\", \"lt\": \"${statMonth}01T000000.000+0800||+1M\" } } } ] } } }",
              "uri": "cloud_platform_bid_business_data/_search",
              "storage": "es-api",
              "filters": [
                {
                  "type": "delete",
                  "fields": [
                    "_index", "_id", "_type"
                  ]
                }
              ],
              "query": [
                {
                  "conditions": {
                    "operator": "and",
                    "conditions": [
                      {
                        "field": "gameName",
                        "operator": "not-empty"
                      }
                    ]
                  },
                  "data": "{ \"term\": { \"log_type\": { \"value\": \"1\" } } }"
                },
                {
                  "conditions": {
                    "operator": "and",
                    "conditions": [
                      {
                        "field": "gameName",
                        "operator": "not-empty"
                      }
                    ]
                  },
                  "data": "{ \"term\": { \"game_name\": { \"value\": \"${gameName}\" } } }"
                },
                {
                  "conditions": {
                    "operator": "and",
                    "conditions": [
                      {
                        "field": "gameName",
                        "operator": "empty"
                      }
                    ]
                  },
                  "data": "{ \"term\": { \"log_type\": { \"value\": \"2\" } } }"
                }
              ]
            }
          },
          {
            "name": "history_inservice_pcu",
            "result": "aggs",
            "config": {
              "type": "es",
              "data": "{ \"aggs\": { \"log_time\": { \"date_histogram\": { \"field\": \"log_time\", \"calendar_interval\": \"1d\", \"time_zone\": \"Asia/Shanghai\", \"min_doc_count\": 1 }, \"aggs\": { \"pcu\": { \"max\": { \"field\": \"stat_count\" } } } } }, \"size\": 0, \"query\": { \"bool\": { \"filter\": [ { \"term\": { \"access_key_id.keyword\": { \"value\": \"${bid}\" } } }, { \"term\": { \"status.keyword\": { \"value\": \"InService\" } } }, { \"range\": { \"log_time\": { \"format\": \"yyyyMMdd'T'HHmmss.SSSZ\", \"gte\": \"${statMonth}01T000000.000+0800\", \"lt\": \"${statMonth}01T000000.000+0800||+1M\" } } } ] } } }",
              "uri": "cloud_platform_pcu_*/_search",
              "storage": "es-api",
              "query": [
                {
                  "conditions": {
                    "operator": "and",
                    "conditions": [
                      {
                        "field": "gameName",
                        "operator": "not-empty"
                      }
                    ]
                  },
                  "data": "{ \"term\": { \"group_mark.keyword\": { \"value\": \"bid_pkg\" } } }"
                },
                {
                  "conditions": {
                    "operator": "and",
                    "conditions": [
                      {
                        "field": "gameName",
                        "operator": "not-empty"
                      }
                    ]
                  },
                  "data": "{ \"term\": { \"game_name.keyword\": { \"value\": \"${gameName}\" } } }"
                },
                {
                  "conditions": {
                    "operator": "and",
                    "conditions": [
                      {
                        "field": "gameName",
                        "operator": "empty"
                      }
                    ]
                  },
                  "data": "{ \"term\": { \"group_mark.keyword\": { \"value\": \"bid\" } } }"
                }
              ],
              "aggs": {
                "fields": [
                  "log_time"
                ],
                "category": "value",
                "values": [
                  "pcu"
                ],
                "key": "key_as_string"
              }
            }
          }
        ]
      }
    }
  ]
}
```