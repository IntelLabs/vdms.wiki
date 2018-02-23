# Hike at Mt Rainier, Images

Continuing the [Simple Example](Simple-Example), we will add some images to
VDMS using the [AddImage](AddDescriptorSet) command, and we will link
those images to the "Hike" event and to the people that are part of that
photo.

We will use the Python Client module to connect to VDMS and send queries.

Let's start by connectin to VDMS.

```python
import vdms

db = vdms.VDMS()
db.connect("localhost") // Will connecto to localhost on port 55555
```

First, lets read the images from some pre-defined location, and place.

```python
blob_arr = []

fd = open("hike/hiking_1.jpg")
blob_arr.append(fd.read())

fd = open("hike/hiking_2.jpg")
blob_arr.append(fd.read())
```

Let's assume that our friend "Tom" is present in the first image,
and that both our friends "Sophia" and "Tom" are present in the second image.

Let's insert the firts image.