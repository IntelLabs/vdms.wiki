### Adding Regions of Interest

Regions of interest are a special kind of entity, similar to images. 
The AddRegion call allows applications to add a region of interest 
to VDMS, where the entity added has a preset class of RegionofInterest.

### Parameters

* [optional] _ref: for reference.

### Blocks
* properties
* [optional] link

One of two properties is required for the AddRegion call: either there 
must be a property "Rectangle" (indicating a rectangular region of 
interest), or a property "Polygon" (indicating a list of coordinates 
that compose a polygonal region of interest). 

The "Rectangle" property has the following form:

    "Rectangle": {"x": , "y":, "w":, "h":}

where x and y are the coordinates of the upper left corner of the
region of interest and w and h are the width and height (respectively) 
of the region. 

The "Polygon" property has the following form: 

    "Polygon": [ "point1": {"x":, "y":}, 
                 "point2": {"x":, "y":}, 
                 "point3": {"x":, "y":}, 
                 ... , 
                 "pointn": {"x":, "y":} ]

where x and y are coordinates in the image. If polygon is defined, a 
minimum of three points must be given. 

### Examples

    // Add a rectangular region of interest

    "AddRegion" : {
        "_ref" : 1234, 
        "properties" : {
            "Rectangle" : {"x": 120, "y": 50, "w": 40, "h": 60}
        }
    }

    // Add a polygonal region of interest

    "AddRegion" : {
        "_ref" : 1234, 
        "properties" : {
            "Polygon" :  [ "point1" : {"x" : 120, "y" :  50}, 
                           "point2" : {"x" : 190, "y" :  75}, 
                           "point3" : {"x" : 230, "y" :  80}, 
                           "point4" : {"x" : 170, "y" : 110}, 
                           "point5" : {"x" : 120, "y" :  50}]
        }
    }

    // Add a region of interest and link to an image

    "AddImage" : {
        "_ref" : 1234, 
        "format" : "png",

       "properties" : {
            "name" : "interesting_stuff"
       }
    }

    "AddRegion" : {
        "_ref" : 1235, 
        "properties" : {
            "Rectangle" : {"x": 120, "y": 50, "w": 40, "h": 60},
            "name" : "Jane Doe"
        },
        "link" : {              // indicates image contains
            "ref" : 1234,       // the region of interest
            "class" : "contains",
            "direction" : "out"
        }
    }