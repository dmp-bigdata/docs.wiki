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

字段配置说明 
#### key
- 配置聚合字段的值怎么取，可取值为 key、 key_as_string。
- 只有当聚合字段为日期时，才能配置key_as_string。

#### fields 
- 多级聚合时，除末尾一级的聚合名称。
- 表示聚合的字段，不带最后一级的聚合字段。
例如示例中聚合有"idc_id"、"game_name"、"idc_name"、"bandwidth"四级字段，只取前三级。
#### category 
- 从最后一级bucket中获取最终值。
- category分为doc_count或者value。

#### indicator (当category="doc_count"时启用)
- 用于末尾一级一个聚合时.
- 聚合指标名称，默认为"count".

#### values (当category="value" 时启用)
- 用于末尾一级多个聚合时


 
## 使用场景 
### 一级聚合

### 多级聚合，最后一级有一个聚合

### 多级聚合，最后一级有多个聚合

```json
{
	"aggs": {
		"fields": [
			"log_time"
		],
		"category": "value",
		"values": [
			"bandwidth",
			"request",
			"flow"
		],
		"key": "key_as_string"
	}
}
```



