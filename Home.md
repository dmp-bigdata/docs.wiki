
## 文档结构

- params
- consts
- cache
- cases

### params


### consts
- [query](https://github.com/dmp-bigdata/docs/wiki/consts-config#consts-typequery)
- [cut](https://github.com/dmp-bigdata/docs/wiki/consts-config#consts-typecut)
- [merge](https://github.com/dmp-bigdata/docs/wiki/consts-config#consts-typemeger)
- [script-date](https://github.com/dmp-bigdata/docs/wiki/consts-config#consts-typescript-date)
- [format-date](https://github.com/dmp-bigdata/docs/wiki/consts-config#consts-typescript-date)

### [cache](https://github.com/dmp-bigdata/docs/wiki/cache)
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
  - [delete](https://github.com/dmp-bigdata/docs/wiki/Filter-Config#filter-typedelete)
  - [json]()
  - [reserve](https://github.com/dmp-bigdata/docs/wiki/Filter-Config#filter-typereserve)
  - [reset](https://github.com/dmp-bigdata/docs/wiki/Filter-Config#filter-typereset)
  