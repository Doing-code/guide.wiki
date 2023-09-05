# ElasticSearch

## 入门 

ElasticSearch是基于Java开发的，所以本身也支持通过Java API的方式对ElasticSearch进行访问。但是ElasticSearch也提供RESTful风格的访问。

### 概念

ElasticSearch与MySQL概念类比：Index <--> Database。Type（类型） <--> Table（表），Document（文档） <--> Row（行），Fields（字段） <--> Colunm（列）。

但是在ElasticSearch7.X中，Type概念被移除。再6.X中，一个Index下只能包含一个Type。

原因是ElasticSearch是全文索引，使用的是倒排索引。如果有Type的概念就与全文索引相违背了。如：

正排（正向）索引

```text
id     content
-----------------
1001   my name is zhang san
1002   my name is li si
```

倒排索引

```text
keyword   id
-------------
name      1001, 1002
zhang     1001
```

#### 创建索引

```text
PUT http://localhost:9200/shopping

# 响应
{
    "acknowledged": true,
    "shards_acknowledged": true,
    "index": "shopping"
}
```

如果使用POST请求则会响应405状态码：`Incorrect HTTP method for uri [/shopping] and method [POST], allowed: [PUT, GET, HEAD, DELETE]`。

原因是PUT请求具有幂等性，即多次请求的结果都是一样的。而POST请求不具备这样的特性。

#### 查询&删除索引

查询指定索引

```text
GET http://localhost:9200/shopping

# 响应
{
    "shopping": {
        "aliases": {},
        "mappings": {},
        "settings": {
            "index": {
                "creation_date": "1693876997352",
                "number_of_shards": "1",
                "number_of_replicas": "1",
                "uuid": "ZvPwPpLITIex0M5o_k4wIg",
                "version": {
                    "created": "7080099"
                },
                "provided_name": "shopping"
            }
        }
    }
}
```

查询所有索引

```text
GET http://localhost:9200/_cat/indices?v

# 响应
health status index    uuid                   pri rep docs.count docs.deleted store.size pri.store.size
yellow open   shopping ZvPwPpLITIex0M5o_k4wIg   1   1          0            0       208b           208b
```

删除指定索引

```text
DELETE http://localhost:9200/shopping

# 响应
{
    "acknowledge": true
}
```

#### 创建文档

POST请求

```text
POST http://localhost:9200/shopping/_doc
{
    "title": "小米",
    "price": 1999.00
}

# 响应
{
    "_index": "shopping",
    "_type": "_doc",
    "_id": "Mkn-YooBgxu02iafh13S",
    "_version": 1,
    "result": "created",
    "_shards": {
        "total": 2,
        "successful": 1,
        "failed": 0
    },
    "_seq_no": 0,
    "_primary_term": 1
}
```

PUT请求

```text
PUT http://localhost:9200/shopping/_doc/1002
{
    "title": "小米1",
    "price": 1999.00
}

# 响应
{
    "_index": "shopping",
    "_type": "_doc",
    "_id": "1002",
    "_version": 1,
    "result": "created",
    "_shards": {
        "total": 2,
        "successful": 1,
        "failed": 0
    },
    "_seq_no": 3,
    "_primary_term": 1
}
```

如需使用PUT请求，则需要在URL后指定id。默认使用POST请求，每次会随机生成一个id。

而请求路径中的`_doc`表示文档数据的意思。

#### 查询文档

指定查询（id）

```text
GET http://localhost:9200/shopping/_doc/1002

# 响应
{
    "_index": "shopping",
    "_type": "_doc",
    "_id": "1002",
    "_version": 1,
    "_seq_no": 3,
    "_primary_term": 1,
    "found": true,
    "_source": {
        "title": "小米1",
        "price": 1999.00
    }
}
```

查询所有

```text
GET http://localhost:9200/shopping/_search

{
    "took": 3,
    "timed_out": false,
    "_shards": {
        "total": 1,
        "successful": 1,
        "skipped": 0,
        "failed": 0
    },

    # 命中的结果
    "hits": {
        "total": {
            "value": 3,
            "relation": "eq"
        },
        "max_score": 1.0,
        "hits": [
            {
                "_index": "shopping",
                "_type": "_doc",
                "_id": "Mkn-YooBgxu02iafh13S",
                "_score": 1.0,
                "_source": {
                    "title": "小米",
                    "price": 1999.00
                }
            },
            ......
        ]
    }
}
```

#### 修改&删除文档

全量更新

```text
PUT http://localhost:9200/shopping/_doc/1001
{
    "title": "小米",
    "price": 2999.00
}

# 响应
{
    "_index": "shopping",
    "_type": "_doc",
    "_id": "1001",
    "_version": 3,
    "result": "updated",
    "_shards": {
        "total": 2,
        "successful": 1,
        "failed": 0
    },
    "_seq_no": 4,
    "_primary_term": 1
}
```

局部更新

`_update`表明是一个更新操作。

```text
POST http://localhost:9200/shopping/_update/1001
{
    "doc": {
        "title": "华为"
    }
}

# 响应
{
    "_index": "shopping",
    "_type": "_doc",
    "_id": "1001",
    "_version": 4,
    "result": "updated",
    "_shards": {
        "total": 2,
        "successful": 1,
        "failed": 0
    },
    "_seq_no": 5,
    "_primary_term": 1
}
```

删除文档

```text
DELETE http://localhost:9200/shopping/_doc/1001

# 响应
{
    "_index": "shopping",
    "_type": "_doc",
    "_id": "1001",
    "_version": 5,
    "result": "deleted",
    "_shards": {
        "total": 2,
        "successful": 1,
        "failed": 0
    },
    "_seq_no": 6,
    "_primary_term": 1
}
```

#### 条件&分页&排序查询

GET请求也能接收请求体，但实际生产中并不会这么做。

条件查询（请求路径携带查询条件）

```text
GET http://localhost:9200/shopping/_search?q=title:小米

# 响应
{
    "took": 2,
    "timed_out": false,
    "_shards": {
        "total": 1,
        "successful": 1,
        "skipped": 0,
        "failed": 0
    },
    "hits": {
        "total": {
            "value": 2,
            "relation": "eq"
        },
        "max_score": 0.28363907,
        "hits": [
            {
                "_index": "shopping",
                "_type": "_doc",
                "_id": "Mkn-YooBgxu02iafh13S",
                "_score": 0.28363907,
                "_source": {
                    "title": "小米",
                    "price": 1999.00
                }
            },
            ......
        ]
    }
}
```

条件查询（请求体携带查询条件）

```text
# POST http://localhost:9200/shopping/_search
GET http://localhost:9200/shopping/_search
{
    "query": {
        "match": {
            "title": "小米"
        }
    }
}
```

全量查询

```text
GET http://localhost:9200/shopping/_search
{
    "query": {
        "match_all": {

        }
    }
}
```

分页查询

> from的公式 =（页码 - 1） * size

```text
# POST http://localhost:9200/shopping/_search
GET http://localhost:9200/shopping/_search
{
    "query": {
        "match_all": {
        }
    },
    "from": 0,
    "size": 2
}
```

查询并展示指定字段

```text
# POST http://localhost:9200/shopping/_search
GET http://localhost:9200/shopping/_search
{
    "query": {
        "match_all": {
        }
    },
    "from": 0,
    "size": 2,
    "_source": ["title"]
}
```

查询排序

> ASC：升序；DESC：降序

```text
# POST http://localhost:9200/shopping/_search
GET http://localhost:9200/shopping/_search
{
    "query": {
        "match_all": {
        }
    },
    "from": 0,
    "size": 2,
    "_source": ["title"],
    "sort": {
        "price": {
            "order": "asc"
        }
    }
}
```

#### 多条件&范围查询

多条件查询（must）

> must等同于 and，should等同于 or

```text
# POST http://localhost:9200/shopping/_search
GET http://localhost:9200/shopping/_search
{
    "query": {
        "bool": {
            "must": [
                {
                    "match": {
                        "title": "华为"
                    }
                },
                {
                    "match": {
                        "price": 3999.00
                    }
                }
            ]
        }
    }
}

# 响应
{
    "took": 2,
    "timed_out": false,
    "_shards": {
        "total": 1,
        "successful": 1,
        "skipped": 0,
        "failed": 0
    },
    "hits": {
        "total": {
            "value": 1,
            "relation": "eq"
        },
        "max_score": 3.1189923,
        "hits": [
            ......
        ]
    }
}
```

多条件查询（or）

```text
# POST http://localhost:9200/shopping/_search
GET http://localhost:9200/shopping/_search
{
    "query": {
        "bool": {
            "should": [
                {
                    "match": {
                        "title": "华为"
                    }
                },
                {
                    "match": {
                        "title": "小米"
                    }
                }
            ]
        }
    }
}
```

范围查询

> should 和 filter 一起使用，会出现should之外的数据，满足filter，但不满足should，即filter和should语句组合查询，会导致should语句失效
>
> should 在与must或者filter同级时，默认是不需要满足should中的任何条件的
>
> 解决方案：1、添加参数 "minimum_number_should_match": 1 这个设置should语句的满足条件值；2、将should嵌在must语句中。解决方案请移步至附录。

```text
# POST http://localhost:9200/shopping/_search
GET http://localhost:9200/shopping/_search
{
    "query": {
        "bool": {
            "should": [
                {
                    "match": {
                        "title": "华为"
                    }
                },
                {
                    "match": {
                        "title": "小米"
                    }
                }
            ],
            "filter": {
                "range": {
                    "price": {
                        "gt": 2000
                    }
                }
            }
        }
    }
}
```

#### 全文检索&完全匹配&高亮查询

ES会将数据文字进行分词拆解操作，并将拆解后的数据保存到倒排索引中，这样即使使用文字的一部分，也能将数据查询。这种方式称为全文检索。

全文检索（match）

```text
# POST http://localhost:9200/shopping/_search
GET http://localhost:9200/shopping/_search
{
    "query": {
        "match": {
            "title": "小华"
        }
    }
}
```

全文检索会将"小华"拆解为"小"，"华"进行匹配。每一个文字都作为独立的个体进行匹配。

完全匹配（match_phrase）

```text
# POST http://localhost:9200/shopping/_search
GET http://localhost:9200/shopping/_search
{
    "query": {
        "match_phrase": {
            "title": "小华"
        }
    }
}
```

完全匹配会将"小华"作为整体进行匹配。

高亮查询

```text
# POST http://localhost:9200/shopping/_search
GET http://localhost:9200/shopping/_search
{
    "query": {
        "match_phrase": {
            "title": "华为"
        }
    },
    "highlight": {
        "fields": {
            "title": {}
        }
    }
}

# 响应
{
    "took": 8,
    "timed_out": false,
    "_shards": {
        "total": 1,
        "successful": 1,
        "skipped": 0,
        "failed": 0
    },
    "hits": {
        "total": {
            "value": 1,
            "relation": "eq"
        },
        "max_score": 2.1189923,
        "hits": [
            {
                "_index": "shopping",
                "_type": "_doc",
                "_id": "1002",
                "_score": 2.1189923,
                "_source": {
                    "title": "华为",
                    "price": 3999.00
                },
                "highlight": {
                    "title": [
                        "<em>华</em><em>为</em>"
                    ]
                }
            }
        ]
    }
}
```

高亮查询就是将需要高亮显示的字段添加特殊的样式。

#### 聚合查询

> 只列举两个常见聚合操作，更多聚合操作查询请参考官网：https://www.elastic.co/guide/en/elasticsearch/reference/8.9/search-aggregations.html

```text
# POST http://localhost:9200/shopping/_search
GET http://localhost:9200/shopping/_search
{
    // 聚合操作
    "aggs": {
        // 聚合名称，任意
        "price_group": {
            // 分组
            "terms": {
                // 聚合字段
                "field": "price"
            }
        },
        "price_avg": {
            // 平均值
            "avg": {
                "field": "price"
            }
        }
    }
}
```

响应

```text
{
    "took": 11,
    "timed_out": false,
    "_shards": {
        "total": 1,
        "successful": 1,
        "skipped": 0,
        "failed": 0
    },
    "hits": {
        "total": {
            "value": 4,
            "relation": "eq"
        },
        "max_score": 1.0,
        "hits": [
            ......
        ]
    },
    # 聚合查询
    "aggregations": {
        "price_group": {
            "doc_count_error_upper_bound": 0,
            "sum_other_doc_count": 0,
            "buckets": [
                {
                    "key": 1999.0,
                    "doc_count": 2
                },
                {
                    "key": 2999.0,
                    "doc_count": 1
                },
                {
                    "key": 3999.0,
                    "doc_count": 1
                }
            ]
        },
        "price_avg": {
            "value": 2749.0
        }
    }
}
```

#### 映射关系

限定field的类型及长度等信息。

如果对已存在的index进行修改mapping，相对比较复杂。以下演示create时的映射关系。

```text
PUT http://localhost:9200/new_shopping/_search
{
    "mappings": {
        "properties": {
            "title": {
                # 全文检索
                "type": "text",
                "index": true
            },
            "name": {
                # 完全匹配
                "type": "keyword",
                "index": true
            },
            "price": {
                "type": "double",
                "index": false
            }
        }
    }
}
```

## 进阶

## 附录

操作不存在的数据时会响应404。

### filter、should一起使用，导致的should语句失效

将should嵌在must语句中。

```text
{
    "query": {
        "bool": {
            "must": {
                "bool": {
                    "should": [
                        {
                            "match": {
                                "title": "华为"
                            }
                        },
                        {
                            "match": {
                                "title": "小米"
                            }
                        }
                    ]
                }
            },
            "filter": {
                "range": {
                    "price": {
                        "gt": 500
                    }
                }
            }
        }
    }
}
```