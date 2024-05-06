## VDMS Server Docker Image

To download the latest docker image and run the VDMS Server:

    # On Linux
    docker run --net=host -d intellabs/vdms:latest

    # On Mac
    docker run -p 55555:55555 -d intellabs/vdms:latest

The VDMS server will be listening to connection
on its default TCP port (55555).

## Environment Variable in Docker Containers
As of v2.8.0, users now have the ability to override the default parameters in config-vdms.json.
Users can specify the newer parameters as an environment variable into the docker container using the prefix `OVERRIDE_`.
For example, to override the `autodelete_interval_s` parameter, you can use the following:
```bash
docker run -d --net=host -e OVERRIDE_autodelete_interval_s=60 intellabs/vdms:v2.8.0
```

<!-- ## VDMS Server + Jupyter Notebook Image

This image contains an instance of VDMS server running,
together with the Python client module and a Jupyter Notebook
ready to use.

Once the docker instance is running, you can go to
your browser and go to localhost:8888 to connect
to the notebook. Password: vdmstest

    # On Linux
    docker run --net=host -d intellabs/vdms:notebook

    # On Mac
    docker run -p 8888:8888 -d intellabs/vdms:notebook

    # Now you can go to your browser and
    # connect to localhost:8888
    # Password: vdmstest

## VDMS Demo

This image contains an instance of the VDMS Server, a Jupyter Notebook,
and sample populated database, and some sample queries to run,
together with the Python client module and a Jupyter Notebook
ready to use.

Once the docker instance is running, you can go to
your browser and go to localhost:8888 to connect
to the notebook. Password: vdmstest

    # On Linux
    docker run --net=host -d intellabs/vdms:demo

    # On Mac
    docker run -p 8888:8888 -d intellabs/vdms:demo

    # Now you can go to your browser and
    # connect to localhost:8888
    # Password: vdmstest -->

## Other Images

VDMS Server Version 2.7.0:

    docker run --net=host -d intellabs/vdms:v2.7.0

