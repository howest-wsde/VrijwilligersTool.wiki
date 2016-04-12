# Using Elasticsearch in php

## example 
```
class SearchController extends Controller
{  
    private function searchForEntityResults($search)
    {
        $query = $this->get('ElasticsearchQuery'); // get instance
        //define params
        $params = [
            'index' => $query->getIndex(),
            'type' => ['volunteer', 'vacancy', 'organisation'],
            'body' => [
                'query' => [
                    'query_string' => [
                        'query' => $search
                    ]
                ]
            ]
        ];
        $result = $query->search($params); // execute
        return $query->getSearchResults(); // either get SearchResults or Enitites (with getEntities(); )
    }        
}
```

## Full $params reference
https://www.elastic.co/guide/en/elasticsearch/client/php-api/current/index.html