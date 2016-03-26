## Watchman Services Endpoints

API root: `http://54.174.131.124/api`

Content-type: `application/json`

1. POST /extract/textract

```
text: "<p>Barack Obama</p>",
mime_type: "text/html"
```

2. POST /extract/run

```
text: "<p>Barack Obama</p>",
mime_type: "text/html",
extract_type: "mitie" # mitie, stanford
```

3. POST /geocoder/forward-geo

```
address: "123 Main St. Austin TX"
```