This is a sample query to find a descriptor set and list the metric, dimension, and engine of the set

`
{ 

    "FindDescriptorSet": {
        "set": "pretty_faces",
        "storeIndex": true,
        "constraints": {
          "name": ["==", "pretty_faces"]
        }
        "results":{
          "list": ["name","metric", "dimension", "engine"]
        }
    }
}`
