Following on from the [GeoPoint](https://github.com/magnatronus/parse-connect/wiki/GeoPoint-Query-Example) query example the code below shows a query against a date field so that a range of date  can be used. This example shows querying  to get records between a start and end date.


```
Map where = { 
  "date": { 
    "\$gte": {"__type": "Date", "iso": start.toIso8601String()},
    "\$lt": {"__type": "Date", "iso": end.toIso8601String()}
  }
};

// now query the server
ParseConnect.ParseResult result = await api.object("Diary").query(
    where: jsonEncode(where)
);
```