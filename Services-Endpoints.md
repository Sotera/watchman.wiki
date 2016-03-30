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

### POST /extract/neuraltalk2

Note: this endpoint responds slowly, since images are processed synchronously. (TODO: return a SHA and allow the client to fetch the caption async)

```
image_url: "https://upload.wikimedia.org/wikipedia/commons/a/a8/Roskilde_Station_2015-03-30-4761.jpg"
```

### POST /geocoder/forward-geo

```
address: "123 Main St. Austin TX"
```
