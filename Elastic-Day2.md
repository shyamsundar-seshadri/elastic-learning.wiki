
# Mapping
In Kibana create mappings for shakespeare sample

`PUT shakespeare`
```
{
 "mappings": {
   "properties": {
    "speaker": {"type": "keyword"},
    "play_name": {"type": "keyword"},
    "line_id": {"type": "integer"},
    "speech_number": {"type": "integer"}
   }
 }
}
```

Load the shakespeare json
From Powershell
`Invoke-RestMethod "http://localhost:9200/shakespeare/_bulk?pretty" -Method Post -ContentType "application/x-ndjson" -InFile ".\shakespeare_6.0.json"`

In kibana
`GET shakespeare/_settings`

`GET shakespeare/_search`
```
  {
  "query": {
    "span_near": {
      "clauses": [
        {"span_term": {  "text_entry": { "value": "henry" } }},
        {"span_term": {  "text_entry": { "value": "fight" } }}
        ],
        "slop": 10,
        "in_order": false
    }
  }
}
```
`GET shakespeare/_search`
``` 
{
  "query": {
    "span_near": {
      "clauses": [
        {"span_term": {  "text_entry": { "value": "soldier" } }},
        {"span_term": {  "text_entry": { "value": "fight" } }}
        ],
        "slop": 10,
        "in_order": false
    }
  }
}
```
`GET shakespeare/_count`

`GET shakespeare/_search`
```
{
  "sort": [
    {
      "line_number.keyword": "desc"
    }
  ]
}
```