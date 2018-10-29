**_Work in Progress_**

### Adding Bounding Boxes

Bounding Boxes are a special kind of entity, similar to images. 
The AddBoundingBox call allows applications to add a region of interest 
to VDMS, where the entity added has a preset class of BoundingBox. 

### Parameters
* [optional] [[_ref|Keywords]]: for reference
* [optional] **image**: reference to an existing image/frame
* [one of] **rectangle** or **polygon**: indicates the boundaries of the BoundingBox

### Blocks
* [optional] [[properties|Block-properties]]
* [optional] [[collections|Block-collections]]

The **image** parameter allows VDMS to create a connection between the image or frame 
and the BoundingBox. While it is not required, it is highly recommended.

In addition, one of two parameters is required for the BoundingBox call: either 
there must be a parameter **rectangle** (indicating a rectangular region of 
interest), or a parameter **polygon** (indicating a list of coordinates 
that compose a polygonal region of interest). 

The **rectangle** parameter has the following form:

    "rectangle": {"x":, "y":, "w":, "h":}

where x and y are the coordinates of the upper left corner of the
region of interest and w and h are the width and height (respectively) 
of the region. 

The **polygon** parameter has the following form: 

    "polygon": [ {"x":, "y":}, 
                 {"x":, "y":}, 
                 {"x":, "y":}, 
                 ... , 
                 {"x":, "y":} ]

where x and y are coordinates in the image. If polygon is defined, a 
minimum of three points must be given. A polygon BoundingBox will 
be constructed in the order that the points are given. The last point given will be connected to the first point given.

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


    // Add a polygonal region of interest
    "AddImage" : {
        "_ref" : 1234, 
        "format" : "png",

       "properties" : {
            "name" : "interesting_stuff"
       }
    }
    "AddBoundingBox" : {
        "_ref" : 2,
        "image" : 1234, 
        "polygon" :  [ {"x" : 120, "y" :  50}, 
                       {"x" : 190, "y" :  75}, 
                       {"x" : 230, "y" :  80}, 
                       {"x" : 170, "y" : 110}]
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