## FindDescriptors Command 

We can perform queries to find descriptors that have some specific properties. We can also perform queries to find descriptors that are similar to some "query" descriptor. Descriptor blob(s) are returned unless "return_blob" is explicitly set to false in the "results" block (please see "results" block).

### Parameters

* name: name of the set.
* [optional] _ref: for reference.
* [optional] k_closest: number of neighbors to be returned.
* [optional] radius: Maximum distance we want this descriptor to be from the query descriptor

### Blocks
* [optional] properties
* [optional] constraints
* [optional] link
* [optional] results

### Examples
For instance, suppose that we want to get all the descriptors from people that have certain age, as we are interested in studying some particular characteristics of those descriptors. 

We can run that query by doing:

    "FindDescriptors": {
        "set": "party_faces",           // Specify the descriptor set
        "constraints": {
            "age": [">=", "30"]          // We want only those which correspond to people
        },                              // 30 years or more older.
        "results": {
            "list": ["age", "gender"]   // We want some properties to be returned
        }
    }

In this case, VDMS will return:

    "FindDescriptors": {
        "status": "success",
        "entities": [
            {                       // Let's say this represents Ricky Fort
                "age": 45,
                "gender": "M"
            },
            {                       // Let's say this represents Regina George
                "age": 32,
                "gender": "F"
            }
        ]
    }          
    + blob                          // The blob is returned using the client library.
                                    // In this case, it will be an array with the values :
                                    // [2.12, 3.4, 56.3, ...](Ricky) and
                                    // [16.5, 4.7, 28.1, ...](Regina)


Suppose that we want to get all the descriptors that are most similar to:

    [16.6, 4.9, 27.8, ...] (query descriptor)

We can run the following query:

    "FindDescriptors": {
        "set": "party_faces",       // Specify the descriptor set
        "k_closest": 2,             // We specify that we want only the two nearest neighbor
        "radius": 243.434,          // We specify max distance we want this
                                    // descriptor to be from the query
        "results": {
            "list": ["_label",      // We want the label assigned to that descriptor
                     "gender",      // its gender
                     "_distance"],  // and its distance to the query descriptor
            "return_blob": False    // We specify that in this case,
                                    // we don't want the actual descriptor to be returned.
        }
    }
     
    + blob                          // The blob is passed using the client library.
                                    // In this case, it will be an array with the values :
                                    // [16.6, 4.9, 27.8, ...] (the query descriptor)

Naturally, the closest neighbor to that query descriptor will be the one that corresponds to Regina George's face.

Assume that the descriptor for Karen Smith also falls within that radius range.

In this case, VDMS will return:

    "FindDescriptors": {
        "status": "success",
        "entities": [
            {
                "_label": "Regina George",
                "gender": "F",
                "_distance": 34.342
            },
            {
                "_label": "Karen Smith",
                "gender": "F",
                "_distance": 287.345
            }
        ]
    }  
