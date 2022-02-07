Go To Kibana Dev Tools

GET _cat/health?v

GET _cat/indices?v

PUT employee/_doc/1
{
  "Name": "Shyam",
  "empid": 1
}

GET employee/_mapping

GET employee/_doc/1

PUT employee/_doc/2
{
  "Name": "Shyamsundar",
  "empid": 2,
  "Address": "Chennai"
}


GET employee/_doc/2

GET employee/_search/

GET employee/_search
{
  "query": {
    "match": {
      "empid": 1
    }
  }
}


POST employee/_doc/2
{
  "Name": "Shyamsundar",
  "empid": 2,
  "Address": "Chennai,TN"
}

GET employee/_search
{
  "query": {
    "match": {
      "empid": 2
    }
  }
}

#Insert Name, age, Address, Designation
POST employee/_doc
{
  "Name": "Shyamsundar",
  "age": 30,
  "Address": "Chennai",
  "Designation": "Senior SDE"
}


GET employee/_search
{
  "query": {
    "match": {
      "Name": "Shyamsundar"
    }
  }
}