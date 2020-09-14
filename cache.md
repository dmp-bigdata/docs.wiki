```json
{
  "cache": {
    "enable": true,
    "round": "d",
    "interval": 86400000
  }
}
```
## enable 是否开启


## interval 缓存时间
缓存时间
单位毫秒

## round 缓存Key生成策略，
用来生成缓存数据对应的Redis Key。

round=请求时间戳，截取到时间单位天（d）。

数据Key = Md5(请求内容-timestamp) + round + appkey

先从Redis查询 数据Key 是否有数据，如果没有数据，再查询数据库或ElasticSearch。
