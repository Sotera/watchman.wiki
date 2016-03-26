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

### POST /geocoder/forward-geo

```
address: "123 Main St. Austin TX"
```