

```
POST _analyze
{
  "analyzer": "fingerprint",
  "text": ["the quick brown the quick fox"]
}

POST _analyze 
{
  "tokenizer": "keyword",
  "filter": ["lowercase"],
  "char_filter": ["html_strip"], 
  "text": "<h1>This is a test</h1>"
}

GET _analyze
{
  "tokenizer": "lowercase",
  "filter": ["ngram",  "stop"],
  "char_filter": ["html_strip"],
  "text": "<H1> This is a Test </H1>"
}

DELETE news

PUT news
{
  "mappings": {
    "properties": {
      "content" : {
        "type": "text",
        "analyzer": "synonyms"
      }
    }
  }, 
  "settings": {
    "analysis": {
      "analyzer": {
        "synonyms": {
          "tokenizer" :  "whitespace",
          "filter": ["synonym"]
        }
      },
      "filter": {
        "synonym":{
          "type" : "synonym",
          "synonyms_path" :"synonym.txt"
        }
      }
    }
  }
}
```
```
POST news/_doc/1
{
  "content" : "Socgen is a good company"
}
 
GET news/_search
{
  "query": {
    "match": {
      "content": "SG"
    }
  }
}
```

GET _cat/indices

GET _cat/shards



Synonym text file
"synonyms" :["SocieteGenerale , Societe Generale, Socgen => SG"]

```
PUT frenchexample 

{
  "settings": {
    "analysis": {
      "analyzer": {
        "arabic" : {
          "tokenizer": "standard",
          "filter" : ["french_stop"]
        }
      }
      , "filter": {
        "french_stop" : {
          "type" :"stop",
          "stopwords" : "_french_"
        }
      }
    }
    
  }
  
}
```
```
POST frenchexample/_doc/1

{
  "content": "Bonjour comment vas-tu"
}


GET frenchexample/_search
{
  "query": {
    "match": {
      "content": "comment"
    }
  }
}
```
```
GET shakespeare/_search
{
  "query":{
    "fuzzy": {
      "text_entry": {"value" :"sizah", "fuzziness": 2}
    }
  }
}
```

#create shakespearenew index, have2 replicas, have number of shards 5 and custom analyzer as synonym


```
PUT shakespearenew
{
  "settings": {
     "index.number_of_shards": 5 ,
     "number_of_replicas": 2,
     "analysis": {
       "analyzer": {
         "synonyms":{
           "tokenizer": "standard", "filter": "synonyms"
         }
       },
       "filter": {
       "synonyms" : 
       {
         
         "type" : "synonym",
          "synonyms_path" :"synonym.txt"
       }
     }
     }
     
  },
  "mappings":{
    "properties": {
      "text_entry" : {
        "type": "text",
        "analyzer": "synonyms"
      }, 
      "speech_number" : {
        "type" :"long"
      }
    }
  }
}

POST _reindex
{
  "source": {"index": "shakespeare"},
  "dest": {"index": "shakespearenew"}
}
```
