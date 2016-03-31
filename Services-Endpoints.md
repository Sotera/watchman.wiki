## Watchman Services Endpoints

API root: `http://54.174.131.124/api`

Content-type: `application/json`

### POST /extract/textract

```
text: "<p>Barack Obama</p>",
mime_type: "text/html"
```

### POST /extract/run

```
text: "<p>Barack Obama</p>",
mime_type: "text/html",
extract_type: "mitie" # mitie, stanford
```

### POST /extract/addimageurls

Note: used in conjunction with /getcaptions for neuraltalk2 processing

```
["https://upload.wikimedia.org/wikipedia/commons/a/a8/Roskilde_Station_2015-03-30-4761.jpg",
"https://upload.wikimedia.org/wikipedia/commons/thumb/8/8a/Kaiseradler_Aquila_heliaca_e_amk.jpg/320px-Kaiseradler_Aquila_heliaca_e_amk.jpg"]

# returns an array of objects with 'sha256sum' property. pass those values to /getcaptions
```

### POST /extract/getcaptions

```
["734f4","938f9"]
```

### POST /geocoder/forward-geo

```
address: "123 Main St. Austin TX"
```
