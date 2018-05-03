## Basic Video Queries
* Insert this Video to  VDMS
* Insert the whole video 
* ( AddVideo command)
* Insert part of the video ( e.g: from min 3 to min 6)  
* AddVideo command with an operations block
* AddVideo ( frame by frame, eg: streaming Video) 
* Read a Video from VDMS
* FindVideo ( whole video or return part of the video)
* FindFrame 


**Inspired by the addImage command, addVideo command will have the same set of blocks, the ONLY difference is set of allowed Operations:**
### AddVideo Command

This call allows the application to add a video in VDMS. The bare minimum
requirement for this call is the video blob. While the application can choose
to associate no properties or no collections with this video, it will make it
harder to find the video later in such situations. In all scenarios, this call
will also lead to an addition of an entity with class "Video" into the
metadata database. If an operation is specified, the operation is performed
before storing the video. If a collection is defined, it will link the image
with that collection. If the information is provided to link this video with some
previously searched or added entity through a user/application specified id,
then such a link is also added to the metadata database.

#### Example
    {    
     "AddVideo":
       {
           format” : store it in this format ( Mp4)
          "properties" : 
           {
           "Name" : "The God Father",
           "Length" : 120 ,
            "Format" : “AVI” // read in this format
           }
       “constraints: {
        “Name” : [ “==” , “ The God Father”] 
       }
      “Operation”:
                 {
               //here add the list of operations you wish to apply to the videao while adding it 
              }
        }
      }

    +blob // the actual video file as a blob
##
### Parameters

* [optional] _ref: for reference.
* [optional] format: Specify the format used to store the video. Default is mp4.

### Blocks

* [optional] operations
* [optional] properties
* [optional] constraints
* [optional] link

#### Example
"AddVideo": {
   {BLOCKS},
}
##

### properties

This can be used for defining application-specific properties for videos,
 or any other entities and connections in the system.
Think of this like columns of a row in a relational database. Properties are
specified as a list of key,value pairs. Property keys are
up to 16 ASCII characters, or if UTF-8, up to 16 bytes. There are no real
restrictions on how many properties an entity can
have and whether all entities of a class have a certain property. It can
evolve as needed. The types for property values could be        
integer (up to 64bit), float, string, boolean, blob, and time.

Time and blob are special properties
that can be difficult to specify due to their representation as strings.
So we have the following way to help applications call them out:

    "key3": {"_date", "Sat Nov 1 18:59:24 PDT 1930"}
    "key4": {"_blob", "ajhgjkfdhsghfdkjgdf"}

#### Example

    "properties": {
        "name": "video1",
        "type": "comedy",
        "hlength": 1024,
        "resoultion": 34.546,
        "date": {"_date", "Sat Jun 14"}
    }

### operations

VDMS allows for operations to be performed to an Videoat insertion and/or
query time. The paln is to support operations like: interval, threshold, crop,
resize. Therefore, those are the operations currently recognized in this
block. More operations can be added in the future.

At least one operation must be defined in the array.

All the parameters are required for each operation.
The parameters for the various operations supported are:

#### Parameters

* **type**: Type of operation [interval, crop, threshold, resize].

* **others (dependent on the type)**:
   * **Interval**:
       *  "unit"   frames, times ( in min, seconds) , or both like 3:12.8 , which means the 8th frame in the 12th second of the 3rd min
       *  "start ": 3 ,
       *  “ end” : 10
        

    * **threshold**:
        * value: is the value of the threshold above which all pixel values are returned and below which all pixel values are zeroed

    * **crop**:
        * "x", "y": specify the starting position x and y.
        * "w", "h": specify the width and height of the crop.

    * **resize**:
        * "w", "h": give the new expected width and height of the image, performs bilinear interpolation entity (entities).

#### Example

    // resize and threshold
    "operations": [
        {
            "type": "resize",
            "w": 200, "h": 200,
        }
        {
            "type": "threshold",
            "value": 155,
        }
    ],


    // Crop and threshold
    "operations": [
        {
            "type": "crop",
            "x": 255, "y": 155,
            "w": 15, "h": 10,
        },
        {
            "type": "threshold",
            "value": 155,
        }
    ],


### FindVideo Command

Works in a similar manner as FindEntity with the exception of returning video
blobs and allowing the possibility of applying operations before returning
those videoblobs.

### Parameters

* [optional] _ref: local id to be used as reference for a given entity.
* [optional] unique: [True or False]. Indicates whether a single element is expected to match that condition.

### Blocks
* [optional] results
* [optional] constraints
* [optional] link
* [optional] operations

If the constraints block is skipped, all entities with the given class are
returned. If the class is skipped, all entities ever added to the system are
returned.

If the requested response was a list with some number of given property keys
Indicates how many values matched the search condition.
If limit is provided, the
number of entries returned will be n <= m (which is the actually matched
quantity)

#  
#### Example
"FindVideo": {
  {BLOCKS},
} 
#

#### Example
    {    
     "FindVideo":
       {
           
          "constarints" : 
           {
           {"Name" : ["==", "The God Father"},
           
           }
      
      
               //here add the list of operations you wish to apply to the video while retrieving it 
              "operations": [
                  { "type": "interval", 
                   "unit": frames,
                   "start" : 20,
                   "end" : 125 
                  }
                 {
                  "type": "resize",
                 "w": 200, "h": 200,
                 }
                 {
                "type": "threshold",
                 "value": 155,
                 }
               ]
           }
    }

    +blob // the actual video file as a blob
##

#### Example
     **Returned Response**:
       "FindVideo":{
	    "status": 0, 
	    "Entities" : [
    	        { 'n' properties BLOCKS for 'n' matched entities } 
             ]
           } 
    ##
####Example
OR
         "FindVideo":{
	  "status": -1,
	  "info": <error message> 
        }
##
