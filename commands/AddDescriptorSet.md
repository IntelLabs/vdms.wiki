## AddDescriptorSet Command (Not Supported, WIP)

A DescriptorSet is a group of descriptors with a fized dinemsionality that are
the result of the same algorithm for feature extraction. For Instance, we can
create a DescriptorSet and insert multiple descriptors obteined by using
OpenFace (128 dimensions), and then index and perfom matching operations over
those descriptors.

This command always conditionally adds a new DescriptorSet with a given name.

This command expects the dimensionality to be specified to create the
apropiate structures on the system and to control later that added descriptors
are of the same dimensionality.

A reference can be used to, for example, link the DescriptorSet to a
collection later.

This command optionally allows the user to specify the metric that will be
used for indexing and matching operations.

Properties can be added to the DescriptorSet , as well as link block can be
used to specify relationships in a similar way AddImage supports.

Link block can be used for creating connections between the inserted object (
Image, Entity, etc) and other, previosly referenced, object.

### Parameters

* name: name of the set.
* dimensions: number of dimensions of the feature vector
* [optional] _ref: for reference.
* [optional] metric: method used to calculate distances (L2 by default)
** "L2" (euclidean distance), "IP" (inner product)
* [optional] approximate: Allow approximate search
** "True", "False"

### Blocks
* [optional] properties
* [optional] link