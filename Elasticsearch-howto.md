# Elasticsearch 

We use the FOSElasticaBundle by and large.  To find out how and why we configured it as we did, read [the documentation of that bundle](https://github.com/FriendsOfSymfony/FOSElasticaBundle/blob/master/Resources/doc/index.md).

## Read all in index
```curl -XGET 'http://localhost:9200/roeselaredev/_search?pretty=true&q=*:*'```

## Read all in type
```curl -XGET 'localhost:9200/roeselaredev/person/_search?pretty=true' -d '{ "query" : {"match_all" : { } } }'```


## Get all indices:
```curl -XGET 'http://localhost:9200/_cat/indices?v'```

## Create index:
```curl -XPUT 'http://localhost:9200/roeselaredev/'```

## Remove all:
```curl -XDELETE 'http://localhost:9200/_all' ```

## Populate:
```php bin/console fos:elastica:populate```