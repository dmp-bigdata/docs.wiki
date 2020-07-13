```json
{
    "params": [{
        "name": "statDate",
        "required": true,
        "trim": true
    }],
    "cases": [
        {
            "result": "aggs",
            "config": {
                "type": "es",
                "data": "{ \"aggs\": { \"idc_id\": { \"terms\": { \"field\": \"idc_id.keyword\", \"size\": 1000 }, \"aggs\": { \"game_name\": { \"terms\": { \"field\": \"game_name.keyword\", \"size\": 1000 }, \"aggs\": { \"idc_name\": { \"terms\": { \"field\": \"idc_cn_name.keyword\", \"size\": 1000, \"order\": { \"bandwidth\": \"desc\" } }, \"aggs\": { \"bandwidth\": { \"max\": { \"field\": \"txbandwidth\" } } } } } } } } }, \"size\": 0, \"query\": { \"bool\": { \"must\": [ { \"match_phrase\": { \"log_type.keyword\": { \"query\": \"bid_pkg_idc_bandwidth\" } } }, { \"match_phrase\": { \"access_key_id.keyword\": { \"query\": \"f6b5aec5e41\" } } } ] } } }",
                "uri": "cloud_platform_d_${statDate}/_search",
                "storage": "es-api",
                "aggs": {
                     "fields":["idc_id","game_name","idc_name"],
                     "category":"value",
                     "values":["bandwidth"],
                     "key": "key"
                }
            }
        }
    ]
}
```

### cases.result=aggs
表示从es中聚合中获取数据

### cases.config.aggs
从es的bucket聚合中获取数据

- 原始数据

- 解析结果






