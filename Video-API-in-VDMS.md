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
#### Example
"AddVideo": {
   {BLOCKS},
}
##
Where Block can be:
*  Collections
*   Operations
*   Properties
*  results
*  Link
 constraints for conditional add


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
