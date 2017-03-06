# ElasticSearch 

> Probably ES version 2.4 https://www.elastic.co/downloads/past-releases/elasticsearch-2-4-0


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


# ElasticSearch in our application

## src/AppBundle/ElasticSearch
Here you'll find all custom classes related to ES in our app.
  
## ElasticsearchQuery
Custom class to be able to query our ES index.  There are several convenience methods here.  Most of them have the option to supply a query according to [the principles outlined here](https://www.elastic.co/guide/en/elasticsearch/client/php-api/2.0/_search_operations.html).  Each search method has the option to either search for the raw json-results, or for the mapped entities.

## ESMapper
Custom class to map a json result from a search to a Doctrine entity.  In effect: results are hydrated to Doctrine objects.