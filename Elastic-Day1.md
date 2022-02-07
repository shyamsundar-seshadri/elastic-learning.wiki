
# Basic Commands
Go To Kibana Dev Tools

`GET _cat/health?v`

`GET _cat/indices?v`

`PUT employee/_doc/1`
`{`
  `"Name": "Shyam",`
  `"empid": 1`
`}`

`GET employee/_mapping`

`GET employee/_doc/1`

`PUT employee/_doc/2`
`{`
  `"Name": "Shyamsundar",`
  `"empid": 2,`
  `"Address": "Chennai"`
`}`


`GET employee/_doc/2`

`GET employee/_search/`

`GET employee/_search`
`{`
  `"query": {`
    `"match": {`
      `"empid": 1`
    `}`
  `}`
`}`


`POST employee/_doc/2`
`{`
  `"Name": "Shyamsundar",`
  `"empid": 2,`
  `"Address": "Chennai,TN"`
`}`

`GET employee/_search`
`{`
  `"query": {`
    `"match": {`
      `"empid": 2`
    `}`
  `}`
`}`

Insert Name, age, Address, Designation
`POST employee/_doc`
`{`
  `"Name": "Shyamsundar",`
  `"age": 30,`
  `"Address": "Chennai",`
  `"Designation": "Senior SDE"`
`}`


`GET employee/_search`
`{`
  `"query": {`
    `"match": {`
      `"Name": "Shyamsundar"`
    `}`
  `}`
`}`

To get settings
`GET employee/_settings`


# Bulk Upload
Reference
https://www.elastic.co/guide/en/kibana/6.8/tutorial-load-dataset.html

## Upload the file using powershell
`Invoke-RestMethod "http://localhost:9200/bank/account/_bulk?pretty" -Method Post -ContentType "application/x-ndjson" -InFile "accounts.json"`

## commands to check whether bulk is successful in Kibana
`GET bank/account/_search`

`GET bank/account/18`

## To get count
`GET bank/account/_count`


## To Delete 
`DELETE bank`
`GET bank/account/_count`

# Searches Advanced
## Search more than one word
To search for both Madison and street
`GET bank/_search`
`{`
   `"query": {`
    `"match": {`
      `"address": "Madison street"`
    `}`
  `}`
`}`

## Alternate way Search
`GET bank/_search`
`{`
   `"query": {`
    `"match": {`
      `"address":{"query" : "lane street", "operator": "or"}`
    `}`
  `}`
`}`

Both words must:
`GET bank/_search`
`{`
   `"query": {`
    `"match": {`
      `"address":{"query" : "295 Lane", "operator": "and"}`
    `}`
  `}`
`}`

## Multi Search
`GET bank/_search`
`{`
   `"query": {`
    `"multi_match": {`
      `"query": "dale adam",`
      `"fields": ["firstname", "lastname"]`
    `}`
  `}`
`}`

## receive only required fields
`GET bank/_search?_source_includes=age,gender`
`{`
   `"query": {`
    `"multi_match": {`
      `"query": "dale adam",`
      `"fields": ["firstname", "lastname"]`
    `}`
  `}`
`}`

## Exclude records having Key word
`GET bank/_search`
`{`
   `"query": {`
     `"query_string": {`
       `"default_field": "address",`
       `"query": "street OR lane NOT Bristol"`
     `}`
   `}`
`}`


## Compound Search

State is DC, Age is 39 and Balance is above 5000
`GET bank/_search`
`{`
  `"query": {`
    `"bool":{`
        `"must": [`
         `{ "match": {"age": "39" }},`
         `{"match": {"state": "DC"}}`
        `],`
        `"filter": [`
          `{`
            `"range": {`
              `"balance": {`
                `"lte": 5000`
              `}`
            `}`
          `}`
          `]`
      `}`
  `}`
`}`

Employer - Fibrodyne, City - Shepersville, Gender - M
`GET bank/_search`
```{
  "query": {
    "bool":{
        "must": [
         { "match": {"employer": "Fibrodyne" }},
         { "match": {"city": "Shepardsville" }},
          { "match": {"gender": "M" }}
        ]
      }
  }
}```