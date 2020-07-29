## consts type=query
表示此常量值是从查询中初始化，支持从数据库、ES中查询。
配置参数：type、name、cases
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
## consts type=cut
表示此常量值是对某个参数进行自定义截取。
配置参数：
type、name、field、start、stop
```json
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
    "interval": 8640000
  },
  "consts": [
    {
      "type": "cut",
      "name": "year",
      "field": "statDate",
      "start": 0,
      "stop": 4
    },
    {
      "type": "cut",
      "name": "month",
      "field": "statDate",
      "start": 4,
      "stop": 6
    },
    {
      "type": "cut",
      "name": "day",
      "field": "statDate",
      "start": 6,
      "stop": 8
    },
    {
      "type": "merge",
      "name": "date",
      "items": [
        "year",
        "month",
        "day"
      ],
      "delimiter": "-"
    }
  ],
  "cases": [
    {
      "config": {
        "type": "batch",
        "items": [
          {
            "name": "history_bandwidth",
            "result": "aggs",
            "config": {
              "type": "es",
              "data": "{ \"aggs\": { \"log_time\": { \"date_histogram\": { \"field\": \"log_time\", \"calendar_interval\": \"1h\", \"time_zone\": \"Asia/Shanghai\", \"min_doc_count\": 0, \"format\": \"yyyy-MM-dd'T'HH:mm:ss.SSSZ\", \"extended_bounds\": { \"min\": \"${date}T00:00:00.000+0800\", \"max\": \"${date}T23:59:59.999+0800\" } }, \"aggs\": { \"bandwidth\": { \"max\": { \"field\": \"max_bandwidth\" } } } } }, \"size\": 0, \"query\": { \"bool\": { \"filter\": [ { \"term\": { \"bid.keyword\": { \"value\": \"${bid}\" } } } ] } } }",
              "uri": "cloud_platform_bandwidth_${statDate}/_search",
              "storage": "es-api",
              "filters": [
                {
                  "type": "reset",
                  "field": "bandwidth",
                  "value": "0",
                  "dataType": "double",
                  "conditions": {
                    "field": "bandwidth",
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
                  "data": "{ \"term\": { \"log_type.keyword\": { \"value\": \"bandwidth_bid_pkg_result_dps\" } } }"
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
                  "data": "{ \"term\": { \"log_type.keyword\": { \"value\": \"bandwidth_bid_result_dps\" } } }"
                }
              ],
              "aggs": {
                "fields": [
                  "log_time"
                ],
                "category": "value",
                "values": [
                  "bandwidth"
                ],
                "key": "key_as_string"
              }
            }
          },
          {
            "name": "history_inservice_pcu",
            "result": "aggs",
            "config": {
              "type": "es",
              "data": "{ \"aggs\": { \"log_time\": { \"date_histogram\": { \"field\": \"log_time\", \"calendar_interval\": \"1h\", \"time_zone\": \"Asia/Shanghai\", \"min_doc_count\": 0, \"format\": \"yyyy-MM-dd'T'HH:mm:ss.SSSZ\", \"extended_bounds\": { \"min\": \"${date}T00:00:00.000+0800\", \"max\": \"${date}T23:59:59.999+0800\" } }, \"aggs\": { \"pcu\": { \"max\": { \"field\": \"stat_count\" } } } } }, \"size\": 0, \"query\": { \"bool\": { \"filter\": [ { \"term\": { \"access_key_id.keyword\": { \"value\": \"${bid}\" } } }, { \"term\": { \"status.keyword\": { \"value\": \"InService\" } } } ] } } }",
              "uri": "cloud_platform_pcu_${statDate}/_search",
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
          },
          {
            "name": "history_enqueue_pcu",
            "result": "aggs",
            "config": {
              "type": "es",
              "data": "{ \"aggs\": { \"log_time\": { \"date_histogram\": { \"field\": \"log_time\", \"calendar_interval\": \"1h\", \"time_zone\": \"Asia/Shanghai\", \"min_doc_count\": 0, \"format\": \"yyyy-MM-dd'T'HH:mm:ss.SSSZ\", \"extended_bounds\": { \"min\": \"${date}T00:00:00.000+0800\", \"max\": \"${date}T23:59:59.999+0800\" } }, \"aggs\": { \"pcu\": { \"max\": { \"field\": \"stat_count\" } } } } }, \"size\": 0, \"query\": { \"bool\": { \"filter\": [ { \"term\": { \"access_key_id.keyword\": { \"value\": \"${bid}\" } } }, { \"term\": { \"status.keyword\": { \"value\": \"Enqueue\" } } } ] } } }",
              "uri": "cloud_platform_pcu_${statDate}/_search",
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
## consts type=meger
表示此常量值是对某几个参数按照分隔符进行拼接。
配置参数：
type、name、items、delimiter
```json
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
    "interval": 8640000
  },
  "consts": [
    {
      "type": "cut",
      "name": "year",
      "field": "statDate",
      "start": 0,
      "stop": 4
    },
    {
      "type": "cut",
      "name": "month",
      "field": "statDate",
      "start": 4,
      "stop": 6
    },
    {
      "type": "cut",
      "name": "day",
      "field": "statDate",
      "start": 6,
      "stop": 8
    },
    {
      "type": "merge",
      "name": "date",
      "items": [
        "year",
        "month",
        "day"
      ],
      "delimiter": "-"
    }
  ],
  "cases": [
    {
      "config": {
        "type": "batch",
        "items": [
          {
            "name": "history_bandwidth",
            "result": "aggs",
            "config": {
              "type": "es",
              "data": "{ \"aggs\": { \"log_time\": { \"date_histogram\": { \"field\": \"log_time\", \"calendar_interval\": \"1h\", \"time_zone\": \"Asia/Shanghai\", \"min_doc_count\": 0, \"format\": \"yyyy-MM-dd'T'HH:mm:ss.SSSZ\", \"extended_bounds\": { \"min\": \"${date}T00:00:00.000+0800\", \"max\": \"${date}T23:59:59.999+0800\" } }, \"aggs\": { \"bandwidth\": { \"max\": { \"field\": \"max_bandwidth\" } } } } }, \"size\": 0, \"query\": { \"bool\": { \"filter\": [ { \"term\": { \"bid.keyword\": { \"value\": \"${bid}\" } } } ] } } }",
              "uri": "cloud_platform_bandwidth_${statDate}/_search",
              "storage": "es-api",
              "filters": [
                {
                  "type": "reset",
                  "field": "bandwidth",
                  "value": "0",
                  "dataType": "double",
                  "conditions": {
                    "field": "bandwidth",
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
                  "data": "{ \"term\": { \"log_type.keyword\": { \"value\": \"bandwidth_bid_pkg_result_dps\" } } }"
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
                  "data": "{ \"term\": { \"log_type.keyword\": { \"value\": \"bandwidth_bid_result_dps\" } } }"
                }
              ],
              "aggs": {
                "fields": [
                  "log_time"
                ],
                "category": "value",
                "values": [
                  "bandwidth"
                ],
                "key": "key_as_string"
              }
            }
          },
          {
            "name": "history_inservice_pcu",
            "result": "aggs",
            "config": {
              "type": "es",
              "data": "{ \"aggs\": { \"log_time\": { \"date_histogram\": { \"field\": \"log_time\", \"calendar_interval\": \"1h\", \"time_zone\": \"Asia/Shanghai\", \"min_doc_count\": 0, \"format\": \"yyyy-MM-dd'T'HH:mm:ss.SSSZ\", \"extended_bounds\": { \"min\": \"${date}T00:00:00.000+0800\", \"max\": \"${date}T23:59:59.999+0800\" } }, \"aggs\": { \"pcu\": { \"max\": { \"field\": \"stat_count\" } } } } }, \"size\": 0, \"query\": { \"bool\": { \"filter\": [ { \"term\": { \"access_key_id.keyword\": { \"value\": \"${bid}\" } } }, { \"term\": { \"status.keyword\": { \"value\": \"InService\" } } } ] } } }",
              "uri": "cloud_platform_pcu_${statDate}/_search",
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
          },
          {
            "name": "history_enqueue_pcu",
            "result": "aggs",
            "config": {
              "type": "es",
              "data": "{ \"aggs\": { \"log_time\": { \"date_histogram\": { \"field\": \"log_time\", \"calendar_interval\": \"1h\", \"time_zone\": \"Asia/Shanghai\", \"min_doc_count\": 0, \"format\": \"yyyy-MM-dd'T'HH:mm:ss.SSSZ\", \"extended_bounds\": { \"min\": \"${date}T00:00:00.000+0800\", \"max\": \"${date}T23:59:59.999+0800\" } }, \"aggs\": { \"pcu\": { \"max\": { \"field\": \"stat_count\" } } } } }, \"size\": 0, \"query\": { \"bool\": { \"filter\": [ { \"term\": { \"access_key_id.keyword\": { \"value\": \"${bid}\" } } }, { \"term\": { \"status.keyword\": { \"value\": \"Enqueue\" } } } ] } } }",
              "uri": "cloud_platform_pcu_${statDate}/_search",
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
## consts type=script-date
表示此常量值是根据一定的format生成日期。
配置参数为：
type、name、value、format
```
{
  "params": [
    {
      "name": "startTime",
      "required": true,
      "trim": true,
      "regex": "\\d{13}"
    }
  ],
  "consts": [
    {
      "name": "startTime",
      "type": "script-date",
      "value": "now(day)",
      "format": "yyyy-MM-dd"
    },
    {
      "name": "stopTime",
      "type": "format-date",
      "value": "now(day)",
      "format": "yyyy-MM-dd"
    }
  ],
  "cases": [
    {
      "config": {
        "type": "db",
        "data": "SELECT name FROM t_test_api where start_time=${startTime}",
        "storage": "default"
      }
    }
  ]
}
```