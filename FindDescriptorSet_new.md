## FindDescriptorSet Command

We can perform queries to find descriptorsset to explicitly perform a store index operation for a specifc index.                          t

### Parameters

* set: name of the set.
* [optional] StoreIndex: to call index_>store().


### Blocks

* [optional] constraints
* [optional] results



### Examples



This is a sample query to find a descriptor set and list the metric, dimension, and engine of the set
```json
{
  "FindDescriptorSet": {
    "set": "testFind",
    "storeIndex": true
  }
}
  

#In this case, VDMS will return:

[
  {
    "FindDescriptorSet": {
      "entities": [
        {
          "VD:descSetPath": "db/descriptors/testFind",
          "VD:dimensions": 128,
          "VD:engine": "FaissFlat"
        }
      ],
      "returned": 1,
      "status": 0
    }
  }
]



  