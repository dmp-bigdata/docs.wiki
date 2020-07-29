
## 文档结构

- params
- consts
- cache
- cases

### params


### consts
- [query](https://github.com/dmp-bigdata/docs/wiki/consts-config)
- [cut](https://github.com/dmp-bigdata/docs/wiki/consts-config)
- [merge](https://github.com/dmp-bigdata/docs/wiki/consts-config)
- [script-date](https://github.com/dmp-bigdata/docs/wiki/consts-config)
- [format-date](https://github.com/dmp-bigdata/docs/wiki/consts-config)

### cache
```json
{
 "cache": {
    "enable": true,
    "round": "m",
    "interval": 60000
  }
}
```
### cases
- type
  - db
  - es
    - [aggs](https://github.com/dmp-bigdata/docs/wiki/es-query)
    - list
  - batch
- filters
  - delete
  - json
  - reserve
  - reset
  