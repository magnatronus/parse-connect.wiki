This shows using the *where* param of an Object query to find data using the **$nearSphere** command. It is easy to build the query as a Map object first and then just **jsonEncode()** it.  For **jsonEncode()** . don't forget to add

    import "dart:convert";


```
// create our Where query as a map
Map where = {
    "Location": {
    "\$nearSphere": {
        "__type": "GeoPoint", "latitude": currentLocation.latitude, "longitude": currentLocation.longitude
    }
    }
};

// now query the server
ParseConnect.ParseResult result = await api.object("Places").query(
    where: jsonEncode(where)
);
  
```