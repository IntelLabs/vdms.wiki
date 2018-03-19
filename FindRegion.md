### Finding Regions of Interest

By default, FindRegion will return a list of entity ids that correspond to regions 
of interest matching the specified criteria. 

### Parameters

* [optional] _ref: local id to be used as reference for a given entity.
* [optional] unique: [True or False]. Indicates whether a single element is expected to match that condition.


### Blocks
* [optional] constraints
* [optional] link


If the constraints block is skipped, all regions of interest are returned. Common 
usage of this call is to specify an image that contains regions of interest (as in 
 "find all the regions of interest in this image") or to find all regions of interest 
with a given name ("find all regions of interest that are of this person").


### Examples

    // Find the regions of interest from the image named "interesting_stuff"

    "FindImage" : {
        "_ref" : 1,
        "constraints" : {
            "name" : "interesting_stuff"
        }
    }

    "FindRegion": {
        "_ref" : 2,
        "link" : { 
            "ref" : 1,
            "class" : "contains"
        }
    }


    // Find all regions of interest that represent Jane Doe

    "FindRegion": {
        "_ref" : 2,
        "constraints" : {
            "name" : "Jane Doe"
        }
    }