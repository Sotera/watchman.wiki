## Watchman Services Endpoints

API root: `/api`

Content-type: `application/json`

### POST /translate/detect

```
{"text": "el perro is muy peludo"}
```

### POST /translate/en

#### text to English

```
{"text": "el perro is muy peludo"}
```

### POST /extract/textract

```
{"text": "<p>Barack Obama</p>",
"mime_type": "text/html"}
```

### POST /extract/entities

```
{"text": "<p>Barack Obama</p>",
"mime_type": "text/html",
"extract_type": "mitie"} # mitie, stanford
```

### POST /extract/addimageurls

Note: used in conjunction with `/getcaptions` for neuraltalk2 processing

```
# post array of image urls
["https://upload.wikimedia.org/wikipedia/commons/a/a8/Roskilde_Station_2015-03-30-4761.jpg",
"https://upload.wikimedia.org/wikipedia/commons/thumb/8/8a/Kaiseradler_Aquila_heliaca_e_amk.jpg/320px-Kaiseradler_Aquila_heliaca_e_amk.jpg"]

# returns an array of objects with 'sha256sum' property. pass those values to /getcaptions
```

### POST /extract/getcaptions

```
# post array of sha id's from /addimageurls
["734f4","938f9"]
```

### POST /geocoder/forward-geo

```
{"address": "123 Main St. Austin TX"}
```

### POST /extract/features

Note: Used in conjunction with `/jobs/status` endpoint.
Currently, must be a public access .zip file.

```
{"archive_url": "https://s3.amazon.com/path/to/file.zip"}

# returns job_id for querying jobs/status endpoint
```

### POST /jobs/status

```
{"job_id": "abc123"}

# returns object with 'status' and 'data' properties. data is a feature vector.
```