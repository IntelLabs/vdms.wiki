
### FindVideo Command

Works in a similar manner as FindEntity with the exception of returning video
blobs and allowing the possibility of applying operations before returning
those videoblobs.



### Parameters
* [optional] [[_ref|Keywords]]: for reference
* [optional] **format**: indicates the format that is required to store the video in 


### Blocks
* [optional] [[results|Block-results]]
* [optional] [[operations|Block-operations]]
* [optional] [[constraints|Block-constraints]]
* [optional] [[link|Block-link]]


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
OR
#### Example
         "FindVideo":{
	  "status": -1,
	  "info": <error message> 
        }
##
