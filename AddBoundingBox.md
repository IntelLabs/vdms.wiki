**_Work in Progress_**

### Adding Bounding Boxes

Bounding Boxes are a special kind of entity, similar to images. 
The AddBoundingBox call allows applications to add a region of interest 
to VDMS, where the entity added has a preset class of BoundingBox. 

### Parameters
* [optional] [[_ref|Keywords]]: for reference
* [optional] **image**: reference to an existing image/frame (from an AddImage or FindImage call earlier in the transaction)
* [required] **rectangle**: indicates the boundaries of the BoundingBox

### Blocks
* [optional] [[properties|Block-properties]]
* [optional] [[collections|Block-collections]]

The **image** parameter allows VDMS to create a connection between the image or frame 
and the BoundingBox. While it is not required, it is highly recommended.

In addition, there must be a parameter **rectangle** (indicating a rectangular region of 
interest) in order to add a BoundingBox to VDMS. 

The **rectangle** parameter has the following form:

    "rectangle": {"x":, "y":, "w":, "h":}

where x and y are the coordinates of the upper left corner of the
region of interest and w and h are the width and height (respectively) 
of the region. 

### Examples

    // Add a rectangular region of interest
    "AddImage" : {
        "_ref" : 1234, 
        "format" : "png",

       "properties" : {
            "name" : "interesting_stuff"
       }
    }
    "AddBoundingBox" : {
        "_ref" : 1, 
        "image": 1234,
        "rectangle" : {"x": 120, "y": 50, "w": 40, "h": 40}
    }


    // Add a region of interest and specify properties
    "AddImage" : {
        "_ref" : 1234, 
        "format" : "png",

       "properties" : {
            "name" : "interesting_stuff"
       }
    }
    "AddBoundingBox" : {
        "_ref" : 1235, 
        "image" : 1234,
        "rectangle" : {"x": 120, "y": 50, "w": 40, "h": 60},
        "properties" : {
            "name" : "Jane Doe"
        }
    }