# Hike at Mt Rainier

In this example, we will use VDMS to store all the photos and metadata
taken during a hiking day at Mount Rainier, WA.

We will use the Python Client module to connect to VDMS and send queries.

Let's start by connectin to VDMS.

    import vdms

    db = vdms.VDMS()
    db.connect("localhost") // Will connecto to localhost on port 55555


Now, let's add some metadata about the place of the hiking.

    props = {}
    props["place"] = "Mt Rainier"
    props["id"] = 04543
    props["type"] = "Volcano"

    addEntity = {}
    addEntity["properties"] = props
    addEntity["class"] = "Hike"

Finally, lets create a query and send it to VDMS.

    query = {}
    query["AddEntity"] = addEntity

    all_queries = []
    all_queries.append(query)

    print "Query Sent: "
    vdms.aux_print_json(all_queries)

    response, res_arr = db.query(all_queries)

This will print:

    Query Sent:
    [
        {
            "AddEntity": {
                "properties": {
                    "type": "Volcano",
                    "place": "Mt Rainier",
                    "id": 2403
                },
                "class": "Hike"
            }
        }
    ]


Now, lets print the response we get from VDMS

    response = json.loads(response)

    print "VDMS Response:"
    vdms.aux_print_json(response))


This will print:

    VDMS Response:
    [
        {
            "AddEntity": {
                "status": 0
            }
        }
    ]

Alright! This means that the server added that entity successfully.

