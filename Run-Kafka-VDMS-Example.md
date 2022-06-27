# Kafka-Connectors for VDMS
**All the sample files of these instructions are in the distributed folder in VDMS**
The folder contains the following files:
* Run docker-compose file:
* > if you are under proxy use this command `docker-compose build --build-arg "HTTP_PROXY=$HTTP_PROXY" --build-arg "HTTPS_PROXY=$HTTPS_PROXY" --build-arg "http_proxy=$HTTP_PROXY" --build-arg "https_proxy=$HTTPS_PROXY"`
* > if you are not behind a proxy type `docker-compose up -d`, -d for the detached mode

1. Docker-compose file that runs one kafka-broker(** broker:19092**), one zookeeper server (2181) and two VDMS servers **(localhost:55560, localhost:55561)**
_to run the file _
`docker-compose up -d` add -d to launch it in detached mode 
2. kafka_sender.h and Kafka_reciever.h files, there are header files that configure the connection between application code,vdms and Kafka. these have been configured to accept the largest message size to accept the blob size like images, descriptors 

![multi-model](![](file:///C:/Users/raltaraw/OneDrive%20-%20Intel%20Corporation/Pictures/VDMS3.0.png))

3. helper.h this header contains the  sample queries ( meta_data, images, descriptors) to VDMS. Also, it contains the code that converts the query from string to proto message and vice versa. 
4. two example applications that  simulate the behavior of multi-modal ( sending blob image, descriptors and meta_data) to the same vdms server,  or to two different vdms servers

to run the examples:
in build folder of VDMS type:
`./distributed/image_data` to run the demo that inserts image data to two VDMS servers at the same time.


