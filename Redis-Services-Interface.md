## Purpose: describes input/output formats for all Redis-based services.

## Input

1. state == "new"
1. other service-dependent attrs

## Output

1. attributes: state, payload
1. state == "processed" when complete
1. state == "error" when error
1. error == error msg if there is an error. otherwise nil or not present.
1. payload is the stringified data array of features or empty if error.

## Testing

1. job should fail when service-dependent attrs are missing and provide error details.
1. job should fail if internal network calls, file ops, any I/O fails.

## TODO

1. create unique redis keys, incl. separating 'features' by featurizer type.
2. decide on a consistent system-testing strategy for all service developers.