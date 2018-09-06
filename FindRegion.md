**_Work in Progress_**

### Finding Regions of Interest

By default, FindRegion will return the regions of interest that match the specified criteria encoded as an image. 
This can be modified by setting the **contents** in the [[results|Block-results]] parameter to false. Using the 
**_roi** keyword in the list option of the results parameter results in FindRegion returning a list of 
the regions of interest (either rectangle or polygon dimensions) matching the specified criteria. 

### Parameters
* [optional] [[_ref|Keywords]]: local id to be used as reference for a given entity.
* [optional] **unique**: indicates whether a single element is expected to match that condition.
* [optional] [one of] **rectangle** or **polygon**: region(s) should be partially or fully within these dimensions
* [optional] **image**: reference to an image or a frame
* [optional] **descriptor**: reference to a descriptor

### Blocks
* [optional] [[constraints|Block-constraints]]
* [optional] [[collections|Block-collections]]
* [optional] [[link|Block-link]]
* [optional] [[results|Block-results]]

If nothing is specified, all regions of interest in VDMS are returned. If **rectangle** or 
**polygon** are specified, the regions returned must be partially or fully within the dimensions indicated 
by the rectangle or polygon. If **image** is specified, the regions of interest must be from that image or 
frame. If **descriptor** is specified, the regions of interest must be described by that descriptor. 

Common usage of this call is to specify an image that contains regions of interest (as in 
 "find all the regions of interest in this image"), to find all regions of interest 
with a given name ("find all regions of interest that correspond to Jane"), or to find 
regions of interest associated with a give descriptor ("find all regions of interest that 
are represented by this descriptor").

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
        "image" : 1
    }

    // Find all regions of interest that represent Jane Doe
    "FindRegion": {
        "_ref" : 2,
        "constraints" : {
            "name" : "Jane Doe"
        }
    }