This shows using the *where* param of an Object query to find data using the **$nearSphere** command. It is easy to build the query as a Map object first and then just **jsonEncode()** it.  For **jsonEncode()**  don't forget to add

    import "dart:convert";

I am storing info on Places with a GeoPoint column (called Location) and needed to query for nearby places, so this is how I did it:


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