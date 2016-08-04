## Purpose: describes input/output formats for all Redis-based services.

## Input

1. state == "new"
1. job_id == id of the job being run
1. other service-specific attrs

## Cosine Similarity specific input
1. query_url == the endpoint to query for data/scrolling
1. result_url == the endpoint to post a result
1. similarity_threshold
1. similarity_method == custom or falconn
1. start_time_ms == timestamp in millis of the window start time
1. end_time_ms == timestamp in millis of the window end time
1. language == en ..?
1. data_type == text or image

## Output

1. attributes: state, data
1. state == "processed" when complete
1. state == "error" when error
1. error == error msg if there is an error. otherwise nil or not present.
1. data: an array of feature values, or empty if error.

## Redis channels
N.B. we will all use the genie:

###Featurize Creation
1. Text Syntax - feature_txt
1. Images      - feature_img

###Cluster Creation
1. Text Syntax Clustering - clust_txt
1. Hashtag Clustering     - clust_hash
1. Image Clustering       - clust_img

## Testing

1. job should fail when service-specific attrs are missing and provide error details.
1. job should fail if internal network calls, file ops, or any I/O fails.

## TODO

1. create unique redis keys, incl. separating 'features' by featurizer type.
2. decide on a consistent system-testing strategy for all service developers.