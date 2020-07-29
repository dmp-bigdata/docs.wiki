## filter type=delete
表述针对查询结果删除指定字段。
配置参数：type、fields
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
## filter type=reserve
表述针对查询结果保留指定字段。
配置参数：type、fields
```
{
  "params": [
    {
      "name": "statDate",
      "required": true,
      "trim": true,
      "regex": "\\d{8}"
    },
    {
      "name": "bid",
      "required": true,
      "trim": true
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
      "name": "current_bandwidth_time",
      "cases": [
        {
          "result": "hits",
          "config": {
            "type": "es",
            "data": "{ \"_source\": [\"log_time\"], \"size\": 1, \"sort\": [ { \"log_time\": { \"order\": \"desc\" } } ], \"query\": { \"bool\": { \"must\": [ { \"term\": { \"log_type.keyword\": \"bandwidth_bid_result_dps\" } }, { \"term\": { \"bid.keyword\": \"${bid}\" } } ] } } }",
            "uri": "cloud_platform_bandwidth_${statDate}/_search",
            "storage": "es-api",
            "filters": [
              {
                "type": "reserve",
                "fields": [
                  "log_time"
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
            "name": "current_bandwidth",
            "result": "hits",
            "config": {
              "type": "es",
              "data": "{ \"_source\": [\"log_time\",\"max_bandwidth\"], \"size\": 1, \"sort\": [ { \"log_time\": { \"order\": \"desc\" } } ], \"query\": { \"bool\": { \"must\": [ { \"term\": { \"log_type.keyword\": \"bandwidth_bid_result_dps\" } }, { \"term\": { \"bid.keyword\": \"${bid}\" } } ] } } }",
              "uri": "cloud_platform_bandwidth_${statDate}/_search",
              "storage": "es-api",
              "filters": [
                {
                  "type": "reserve",
                  "fields": [
                    "max_bandwidth",
                    "log_time"
                  ]
                }
              ]
            }
          },
          {
            "name": "current_bandwidth_top5_game",
            "result": "hits",
            "config": {
              "type": "es",
              "data": "{ \"_source\": [\"game_name\",\"pkg_name\",\"max_bandwidth\"], \"size\": 5, \"sort\": [ { \"max_bandwidth\": { \"order\": \"desc\" } } ], \"query\": { \"bool\": { \"must\": [ { \"term\": { \"log_type.keyword\": \"bandwidth_bid_pkg_result_dps\" } }, { \"term\": { \"bid.keyword\": \"${bid}\" } }, { \"term\": { \"log_time\": { \"value\": \"${current_bandwidth_time}\" } } } ] } } }",
              "uri": "cloud_platform_bandwidth_${statDate}/_search",
              "storage": "es-api",
              "filters": [
                {
                  "type": "reserve",
                  "fields": [
                    "max_bandwidth",
                    "game_name",
                    "pkg_name"
                  ]
                }
              ]
            }
          }
        ]
      }
    }
  ]
}
```
## filter type=reset
表述针对查询结果指定字段符合condition后进行值（指定字段类型）的替换。
配置参数：type、field、value、dataType、conditions
```
{
  "params": [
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
    "round": "h",
    "interval": 3600000
  },
  "cases": [
    {
      "config": {
        "type": "batch",
        "items": [
          {
            "name": "last_24h_business_data",
            "result": "aggs",
            "config": {
              "type": "es",
              "data": "{ \"size\": 0, \"aggs\": { \"log_time\": { \"date_histogram\": { \"field\": \"log_time\", \"calendar_interval\": \"1h\", \"time_zone\": \"Asia/Shanghai\", \"min_doc_count\": 0, \"extended_bounds\": { \"min\": \"now-24h/h\", \"max\": \"now-1h/h\" } }, \"aggs\": { \"cid_count_100122\": { \"cardinality\": { \"field\": \"cloud_id.keyword\" } }, \"uid_count_100122\": { \"cardinality\": { \"field\": \"user_id.keyword\" } }, \"cid_count_12045\": { \"sum\": { \"field\": \"has_12045\" } }, \"uid_count_12045\": { \"cardinality\": { \"field\": \"uid_12045.keyword\" } }, \"avg_cloud_play_time_cid\": { \"avg\": { \"field\": \"user_cloud_play_time\" } }, \"total_cloud_play_time\": { \"sum\": { \"field\": \"user_cloud_play_time\" } }, \"avg_start_time\": { \"avg\": { \"field\": \"interval_100122_to_12045\" } }, \"avg_user_play_time_uid\": { \"bucket_script\": { \"buckets_path\": { \"uid_count_100122\": \"uid_count_100122.value\", \"total_cloud_play_time\": \"total_cloud_play_time.value\" }, \"script\": \"return params.total_cloud_play_time / params.uid_count_100122\" } }, \"trans_rate_uid\": { \"bucket_script\": { \"buckets_path\": { \"uid_count_100122\": \"uid_count_100122.value\", \"uid_count_12045\": \"uid_count_12045.value\" }, \"script\": \"return params.uid_count_12045*100 / (params.uid_count_100122 == 0 ? 1: params.uid_count_100122)\" } }, \"trans_rate_cid\": { \"bucket_script\": { \"buckets_path\": { \"cid_count_100122\": \"cid_count_100122.value\", \"cid_count_12045\": \"cid_count_12045.value\" }, \"script\": \"return params.cid_count_12045*100 / (params.cid_count_100122 == 0 ? 1: params.cid_count_100122)\" } } } } }, \"query\": { \"bool\": { \"must\": [ { \"term\": { \"type.keyword\": \"cloud_id\" } }, { \"term\": { \"access_key_id.keyword\": \"${bid}\" } }, { \"range\": { \"log_time\": { \"gte\": \"now-24h/h\", \"lt\": \"now/h\" } } } ] } } }",
              "uri": "cloud_platform_hopper_*/_search",
              "storage": "es-api",
              "filters": [
                {
                  "type": "reset",
                  "field": "trans_rate_cid",
                  "value": "100",
                  "dataType": "double",
                  "conditions": {
                    "field": "trans_rate_cid",
                    "operator": "empty"
                  }
                },
                {
                  "type": "reset",
                  "field": "trans_rate_uid",
                  "value": "100",
                  "dataType": "double",
                  "conditions": {
                    "field": "trans_rate_uid",
                    "operator": "empty"
                  }
                },
                {
                  "type": "reset",
                  "field": "avg_start_time",
                  "value": "0",
                  "dataType": "double",
                  "conditions": {
                    "field": "avg_start_time",
                    "operator": "empty"
                  }
                },
                {
                  "type": "reset",
                  "field": "avg_cloud_play_time_cid",
                  "value": "0",
                  "dataType": "double",
                  "conditions": {
                    "field": "avg_cloud_play_time_cid",
                    "operator": "empty"
                  }
                },
                {
                  "type": "reset",
                  "field": "avg_cloud_play_time_uid",
                  "value": "0",
                  "dataType": "double",
                  "conditions": {
                    "field": "avg_cloud_play_time_uid",
                    "operator": "empty"
                  }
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
                  "data": "{ \"term\": { \"game_name.keyword\": { \"value\": \"${gameName}\" } } }"
                }
              ],
              "aggs": {
                "fields": [
                  "log_time"
                ],
                "category": "value",
                "values": [
                  "uid_count_12045",
                  "avg_start_time",
                  "avg_cloud_play_time_cid",
                  "cid_count_12045",
                  "total_cloud_play_time",
                  "cid_count_100122",
                  "uid_count_100122",
                  "avg_user_play_time_uid",
                  "trans_rate_uid",
                  "trans_rate_cid"
                ],
                "key": "key_as_string"
              }
            }
          },
          {
            "name": "last_24h_inservice_pcu",
            "result": "aggs",
            "config": {
              "type": "es",
              "data": "{ \"aggs\": { \"log_time\": { \"date_histogram\": { \"field\": \"log_time\", \"calendar_interval\": \"1h\", \"time_zone\": \"Asia/Shanghai\", \"min_doc_count\": 0, \"extended_bounds\": { \"min\": \"now-24h/h\", \"max\": \"now-1h/h\" } }, \"aggs\": { \"pcu\": { \"max\": { \"field\": \"stat_count\" } } } } }, \"size\": 0, \"query\": { \"bool\": { \"filter\": [ { \"term\": { \"access_key_id.keyword\": { \"value\": \"${bid}\" } } }, { \"term\": { \"status.keyword\": { \"value\": \"InService\" } } }, { \"range\": { \"log_time\": { \"gte\": \"now-24h/h\", \"lt\": \"now/h\" } } } ] } } }",
              "uri": "cloud_platform_pcu_*/_search",
              "storage": "es-api",
              "filters": [
                {
                  "type": "reset",
                  "field": "pcu",
                  "value": "0",
                  "dataType": "double",
                  "conditions": {
                    "field": "pcu",
                    "operator": "empty"
                  }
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