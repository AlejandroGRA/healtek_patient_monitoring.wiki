## Sensor
It is valid to understand it as a medical device. This service is a container that executes a Python 3.8 script. This script creates an instance of a simulated biometric sensor, and then calling a function each 5 seconds that publish the data via MQTT to the Mosquitto container. 
### A message sample
Each five seconds a message is published. This message is JSON formatted, and contains 5 parameters:
- **id**. Is the unique identification for each sensor. To simplify the demo, the sensor id is the same as the patient id. Integer value type. Range [1].
- **time**. Represents where the data has been read from the patient. Each time the sensor reads the data, a timestamp is generated accordingly. This is of great value for data governance, data quality purposes. Nevertheless, as we will see, the format will require a few changes. Datetime value type.
- **temp**. The temperature of the patient's body. This is a biometric reading. Integer value type. Range [30-40].
- **bpm**. The beats per minute of the patient's. This is a biometric reading. Integer value type. Range [30-220].
- **cpu**. The CPU usage of the sensor. Float value type. Range [0-1].
### The script
A quick review of the code used to simulate a sensor:
1. Dependencies:
```
import json
import time
import random
import paho.mqtt.client as mqtt
```
**json** library is imported to format the message the sensor will publish, **time** to generate the timestamp when the sensor reads the patient biometric values, **random** to randomize the values generated, and finally [paho-mqtt](https://pypi.org/project/paho-mqtt/) to publish the data to the MQTT broker using the MQTT protocol.
2. Sensor class and atributtes:
Print a message when a new sensor instance is created. Then declare the attributes of the sensor and initilialize them.
```
class Sensor:
    def __init__(self):
        print("Sensor initialized")
        self.id = 1
        self.timestamp = time.strftime("%Y-%m-%d %H:%M:%S", time.gmtime())
        self.temperature = random.randrange(30, 40)
        self.bpm = random.randrange(30, 220)
        self.cpu = random.uniform(0,1)
``` 
3. Sensor methods:
- The __str__ method is programmed to show the attributes of the sensor when a sensor object instance is printed.
- get_data() returns a json formatted string representing a biometric values reading from the patient.
```
    def __str__(self):
        return "id_patient: " + str(self.id) + "time: " + str(self.timestamp) + "\n" + "temperature: " + str(self.temperature) + \
               "\n" + "bpm: " + str(self.bpm)

    def get_data(self):
        self.timestamp = time.strftime("%Y-%m-%d %H:%M:%S", time.gmtime())
        self.temperature = random.randrange(30, 40)
        self.bpm = random.randrange(30, 220)
        self.cpu = random.uniform(0,1)
        data_set = {"id": self.id, "time": self.timestamp, "temp": self.temperature, "bpm": self.bpm, "cpu": self.cpu}
        json_dump = json.dumps(data_set)

        return json_dump
```
4. MQTT publishing configuration:
As each container is sharing the same "pfm" network over Docker Compose, I am able to reference each container (service) by its name inside of this network. That is why is enough to specify "mosquitto" instead of the broker url. The conventional port for MQTT protocol is the 1883. I want to keep alive the conection just about a minute when no sensor is publishing. The topic is whatever you may want to call it, in this case is "test". Then, paho library is used by creating an instance of client for MQTT service, and then configuring the conection with the previous defined parameters. Finally, a sensor instance comes to life.
```
broker = "mosquitto"
port = 1883
keep_alive = 60

topic = 'test'

client = mqtt.Client()
client.connect(broker, port, keep_alive)
sensor = Sensor()
```
5. Publishing loop
The final step is to actually publish the data to the broker. We make this by using client.publish method, and waiting 5 seconds between each message.
```
while True:
    time.sleep(5)
    client.publish(topic, sensor.get_data())
```
### Creating a container
Now that I have the script, I have to build a container in which the script is going to be executed. Docker provides a straight forward way to accomplish this via Dockerfile. This file contains a set of instructions to build the image for the sensor and then deploy it as a service via Docker Compose. For now, let see the Dockerfile commands to understand how it is build:
```
FROM python:3
ADD sensor.py /
RUN pip install paho-mqtt
CMD [ "python", "./sensor.py" ]
```
This means: From the python 3 image, we are going to add the previous .py sensor script (as the Dockerfile is in the same directory that the .py script, its path it is just sensor.py/) and then execute the command "pip install paho-mqtt" to get the dependencies of the script. Finally, run the script from the command prompt of the image "python sensor.py". 

Then, just by opening a terminal in the same path as the Dockerfile is and running the next command, you will be able to build the image that will be used for the container (actually, this process is made by Docker Compose when it first launches the project, as it is specified in the docker-compose.yml file):
```
$ docker build .
```
## Eclipse Mosquitto MQTT Broker
### What is and Why Eclipse Mosquitto
This service is the central point where all the data from all the sensor lives. When the sensor published for the first time to the "test" topic, the topic is automatically created. This topic has the structure of a FIFO queue, where the first message to enter the topic is the first one to exit. The great advantage of having a MQTT broker in the architecture is to have a single point of access for all sensors data. This simplifies the structure and management of not only the services, but also the data pipeline. 

When the topic is receiving messages, it is posible to start sending them to the subscribed services. In Healtek, at the moment, NiFi is the suscriber of the topic, but the flexibility of having a broker is to have the chance to subscribe as many services as needed at any time, and the broker will take care of sending them the data by itself. 

Mosquitto has been chosen because is very light weight and suitable for use on all devices from low power single board computers to full servers, while being simple to use and having a high number of possible configurations.

[Check the official Eclipse Mosquitto Documentation](https://mosquitto.org/documentation/)

## Apache NiFi
### What is and Why Apache NiFi
This is where the data is ingested, processed and loaded into Elasticseach cluster. Apache NiFi provides a simple way to create and mantain a fully automated dataflow between systems, through an user interface. We have chose NiFi mainly because its flexibilty. Going deep into the reasons, some of the **features that made NiFi to be part of Healtek are**:

- Is provides a easy access to configure, debug and monitor the data pipeline, having great visibilty of what is going on at every step of the processing.
- NiFi is highly configurable:
  - Loss tolerant vs guaranteed delivery. When we are having to enrich data and processing very sensitive information, is key to not miss a step while handling data.
  - Low latency vs high throughput. One if the business requirements is to be flexible. Today, we are writing to Elasticsearch each couple of secords, but tomorrow we may need to write to a relational database in a more _old school_ batch way.
  - Data flow can be modified at runtime. 
- Data Provenance. Today, if your data is not governed and tracked, specially while dealing with sensitive data, you may not only experience trouble when trying to make right decisions from your data, but also while trying to meet the regulations requirements in the real world.
  - Track dataflow from beginning to end.
- Possibility to develop our own connectors and data processors from an archetype.
- It can be secured. This is mandatory for enterprises which use health data.
  - SSL, SSH, HTTPS, encrypted content, etc...
  - Multi-tenant authorization and internal authorization/policy management.

[Check the Apache NiFi Documentation](https://nifi.apache.org/docs.html)
### Template processors
Talking about Healtek, NiFi takes part when the Mosquitto broker "test" topic is available to be subscribed from. The main tasks for NiFi to accomplish are:

#### 1. Ingest the data with an MQTT connector.
This is achieved with the **ConsumeMQTT** processor. The configuration specified is the following:
[![nifi-consume-mqtt.png](https://i.postimg.cc/tCG2hVR7/nifi-consume-mqtt.png)](https://postimg.cc/CdJG05qV)

#### 2. Modify the data. The changes to be made to each of the messages consumed are:
a. Cut out the cpu usage parameter. We are not interested in consuming storage space (and money) by saving unnecessary bytes.  
b. Change the name of each of the values. Explicit > implicit. Let's make the parameters name representative enough for business people to understand.
This two previous points are executed in the **JoltTransformJSON**. This processor requires to specify the type of transformation and the mapping between the current and the wanted state of the key/value pairs in a json. I developed jolt transformations on this [jolt json site](https://jolt-demo.appspot.com/#inception). The result is:

[![nifi-jolt-transform-json1.png](https://i.postimg.cc/WzTScQHg/nifi-jolt-transform-json1.png)](https://postimg.cc/gXt3vBd2)

c. Change the date format. This is key, because if the format is compliant with the one specified by Elasticsearch, we can avoid creating the index by hand by taking advantage of the dynamic mapping of parameters types. If we would had left the date format separated by dashes, Elasticsearch would have interpreted it as string type, making it impossible to create visualizations and alerts, as it is a key parameter for such tasks. 

Nevertheless, achieving this simple transformation is not trivial in NiFi. This is because NiFi cannot transform json values directly. The json parameter has to be set as an FlowFile attribute with the **EvalJsonPath** processor first:
[![nifi-evaluate-json-path.png](https://i.postimg.cc/RhY3LtKh/nifi-evaluate-json-path.png)](https://postimg.cc/WqMb2h9c)
Then, the json parameter can be referenced within the **JoltTransformJSON** processor. The jolt is a bit tricky in this part as the available transformations via jolt at the moment are very limited. I got it by using the only two available string transformations, string slicing and concatenation:
[![nifi-jolt-transform-json2.png](https://i.postimg.cc/BZ710rk3/nifi-jolt-transform-json2.png)](https://postimg.cc/JtJh32RY)
#### 3. Write the data to Elasticsearch.
Now that the messages are with representative names for business people, the date format is the required for dynamic mapping in Elasticsearch and only the interesting message data is filtered in, the data can be written to the Elasticsearch cluster. The **PutElasticseachHttp** processor is used for this:
[![nifi-putelasticsearchhttp.png](https://i.postimg.cc/3JDWHd2j/nifi-putelasticsearchhttp.png)](https://postimg.cc/6ytBr6jT)
As it can be seen on the previous picture, the number of messages written at once in the Elasticsearch cluster can be changed. For this demo, we have chosen 50 messages at a time. This parameter have a crucial impact in the performance of the application. Setting the number at lower values implies a faster response in alerting the users when the patient reach an _alert-triggering_ situation, but also demands more resources from the machine hosting Healtek and writing operations are more frequent. Balancing response time and Elasticsearch cluster resources is key to achieve efficiency and efectiveness and a key point in the architecture of the application. 

The sequence of the processor can be seen in the final template:

[![nifi-overview.png](https://i.postimg.cc/y8zSdhj6/nifi-overview.png)](https://postimg.cc/ZCVqsdXX)

## Elasticsearch Cluster
### Why Elasticsearch
We decided to have a two-node cluster of Elasticsearch because it brings a nice balance between resources consumption and resilience to failures. Elasticsearch is a NoSQL database, specially fast when queried, making possible to run real-time queries. It allows a nice writing rate, about a couple of seconds, which is enough for the application to meet the requirements. Elasticsearch is not a new technology, specially talking about Big Data ecosystem. It has been around since 2010, and the community behind is alive and the development of new releases is pretty active. More relevant than that are the functionalities that provides, as we covered every requirement thanks to that. Those are the main factors that made Elasticsearch part of the Healtek solution.

You can see specific configurations for Elasticsearch services in Healtek at [YML file](https://github.com/AlejandroGRA/healtek_patient_monitoring/wiki/Services#yml-file).
 
### What is Elasticsearch
Looking at what Elasticsearch actually is, it is a distributed document store. Instead of storing information as rows of columnar data, Elasticsearch stores complex data structures that have been serialized as JSON documents. When you have multiple Elasticsearch nodes in a cluster, stored documents are distributed across the cluster and can be accessed immediately from any node.

When a document is stored, it is indexed and fully searchable in near real-time--within 1 second. Elasticsearch uses a data structure called an inverted index that supports very fast full-text searches. An inverted index lists every unique word that appears in any document and identifies all of the documents each word occurs in.

An index can be thought of as an optimized collection of documents and each document is a collection of fields, which are the key-value pairs that contain your data. By default, Elasticsearch indexes all data in every field and each indexed field has a dedicated, optimized data structure. For example, text fields are stored in inverted indices, and numeric and geo fields are stored in BKD trees. The ability to use the per-field data structures to assemble and return search results is what makes Elasticsearch so fast.

[Check the Elasticseach Documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html)

## Kibana
### What is and Why Kibana
Kibana is part of the Elasticstack and provides a perfect integration with Elasticsearch. If we add the mind-blowing possibilities to consume the data from Elasticsearch: dashboards, automatic reporting, queries, monitoring, alerting, machine learning jobs, and a big etc. it makes it obvious why Kibana has been chosen as the final service in the architecture.

[Check Kibana Documentation](https://www.elastic.co/guide/en/kibana/7.10/index.html)

Please check [how to create alerts and visualizations in Kibana](https://github.com/AlejandroGRA/healtek_patient_monitoring#create-custom-alerts-in-kibana-).
### See how the indexes are doing
From http://localhost:5601 main page, navigate to Stack Management > Index Management. 

[![Kibana-index-management.png](https://i.postimg.cc/9F7Xk076/Kibana-index-management.png)](https://postimg.cc/PPdkptKy)

Then, select the index of your preference to see the state (green, as Healtek has two nodes). From here you can rebuild and flush your indexes too:

[![kibana-index-state.png](https://i.postimg.cc/Jnz4YQNx/kibana-index-state.png)](https://postimg.cc/NyZc5mP2)

Stats and Settings. To change the settings, just modify the json and save it.   

[![kibana-index-settings.png](https://i.postimg.cc/jjQLF5Gx/kibana-index-settings.png)](https://postimg.cc/R3hS3MSy)

And mappings. See in the following image how, thanks to the data transformations performed in NiFi Elasticseach dynamically mapped timestamp field to date correctly, a crucial step to make things work in Kibana:

[![kibana-index-mapping.png](https://i.postimg.cc/RhPCzJRm/kibana-index-mapping.png)](https://postimg.cc/GTynF2Vg)

## Docker Compose
At this point we will provide the reason why we used Compose to manage the application, what it is and finally, an overview of the configuration of each service within the docker-compose.yml file.
### Why Docker Compose
Docker Compose is the natural step after using Docker. I started to develop and launching the first services as single containers with Docker in the initial stages of Healtek development. Soon, it became tedious having to launch, stop, remove and passing parameters one container at a time. Docker Compose was already installed on my machine so I was basically a .yml file of distance from saving a lot of time to launch the application. I am considering Kubernetes as a next step as it has a nice community and documentation behind to learn a lot from and also a very powerful set of features, like scaling resources as needed, which is handy while more patients join Healtek.
### What is Docker Compose 
Compose is a tool for defining and running multi-container Docker applications. With Compose, you use a YAML file to configure your application’s services. Then, with a single command, you create and start all the services from your configuration. To learn more about all the features of Compose, see the list of features.

Compose works in all environments: production, staging, development, testing, as well as CI workflows. You can learn more about each case in Common Use Cases.

Using Compose is basically a three-step process:

    Define your app’s environment with a Dockerfile so it can be reproduced anywhere.

    Define the services that make up your app in docker-compose.yml so they can be run together in an isolated environment.

    Run docker-compose up and Compose starts and runs your entire app.


[Check the Docker Compose Documentation](https://docs.docker.com/compose/)
### YML file

See the available configurations for [version 3 Docker Compose file](https://docs.docker.com/compose/compose-file/).

Now, let's see each part of the YML Docker Compose file:

#### 1. Declare the version of the Docker Compose file 

The version used is going to determine the format, names and functionalities of your .yml configuration file.

```
version: '3.4'
```
#### 2. Declare the services (containers) 

Initialize their environment, network, ports and many other configurations.

The **sensor** service is a container that has to be built before being run. If it is already built, Docker Compose will notice and therefore won't run again the building process. 
- Just specify the path (context) and the name of the Dockerfile (Dockerfile). 
- Then, the container name (container_name) that will be used inside the network, this name can be used by other services of the network to connect with it. 
- The network where the container will be part of. Be aware that the container can connect only with the containers that share the same network. 
- And with depends_on you can tell Compose to launch a service before, if it is necessary for the current one to launch and run correctly. In this case, I need to have Mosquitto available to publish messages to it, otherwise it will cause an error and the sensor container will fail to run.
```
services:

  sensor:
    build:
      dockerfile: Dockerfile
      context: ./sensor
    container_name: sensor
    networks:
      - pfm
    depends_on:
      - mosquitto
```
**Eclipse Mosquitto** service is simple, and so it is its configuration for this project. As it is an image available in the Docker Hub, it just need the version number tag (specify the version whenever possible as "latest" tag can bring you compatibility issues in the long run). Write the image name followed by a colon and the version number in the image parameter as follows:
```
  mosquitto:
    image: eclipse-mosquitto:1.6.12
    container_name: mosquitto
    ports:
      - "1883:1883"
    networks:
      - pfm
```
**Apache NiFi** config is pretty standard, just be careful with the ports, this configuration may clash with your host environment, because 8080 port is not that rare to be used. Feel free to change it to fit your needs.
```
  nifi:
    image: apache/nifi
    container_name: nifi
    ports: 
      - "8080:8080"
    networks:
      - pfm
```
The **Elasticsearch** cluster configuration requires special attention:
- Please note that you must bring up a container for each node (elasticsearch1, elasticseach2).
- For each container (node) specify the iamge, name, ports, and networks as usual.
- The environment part is where Docker Compose will take the values for the variables that we declare and write them into the elasticsearch.yml file each time Compose create (or restart) the container. This .yml file is the main configuration file for Elasticsearch.
  - node.name is declaring the name of the node as you may have noticed.
  - cluster.name is the name of the cluster this node is going to be. Make sure you write the exact same name for all your nodes.
  - [discovery.seed_hosts](https://www.elastic.co/guide/en/elasticsearch/reference/current/modules-discovery-settings.html) provides a list of the addresses of the master-eligible nodes in the cluster. May also be a single string containing the addresses separated by commas. Each address has the format host:port or host. The host is either a host name to be resolved by DNS, an IPv4 address, or an IPv6 address.
  - [cluster.initial_master_nodes](https://www.elastic.co/guide/en/elasticsearch/reference/master/important-settings.html#initial_master_nodes) When you start an Elasticsearch cluster for the first time, a cluster bootstrapping step determines the set of master-eligible nodes whose votes are counted in the first election. In development mode, with no discovery settings configured, this step is performed automatically by the nodes themselves. Because auto-bootstrapping is inherently unsafe, when starting a new cluster in production mode, you must explicitly list the master-eligible nodes whose votes should be counted in the very first election. You set this list using the cluster.initial_master_nodes setting.
  - [bootstrap.memory_lock](https://www.elastic.co/guide/en/elasticsearch/reference/master/setup-configuration-memory.html#bootstrap-memory_lock) when set to true, it locks the process address space into RAM, preventing any Elasticsearch heap memory from being swapped out.
  - xpack.watcher.enabled makes visible the [Watcher](https://www.elastic.co/guide/en/kibana/current/watcher-ui.html) functionality from Kibana.
  - "[ES_JAVA_OPTS](https://www.elastic.co/guide/en/elasticsearch/reference/current/important-settings.html#heap-size-settings)=-Xms512m -Xmx512m". By default, Elasticsearch tells the JVM to use a heap with a minimum and maximum size of 1 GB. When moving to production, it is important to configure heap size to ensure that Elasticsearch has enough heap available. In this case I am setting it to 512 MB.
```
  elasticsearch1:
    image: docker.elastic.co/elasticsearch/elasticsearch:7.10.0
    container_name: elasticsearch1
    ports:
      - "9200:9200"
      - "9300:9300"
    networks:
      - pfm
    environment:
      - node.name=elasticsearch1
      - cluster.name=docker-cluster
      - discovery.seed_hosts=elasticsearch2
      - cluster.initial_master_nodes=elasticsearch1,elasticsearch2
      - bootstrap.memory_lock=true
      - xpack.watcher.enabled=true
      - "ES_JAVA_OPTS=-Xms512m -Xmx512m"
    ulimits:
      memlock:
        soft: -1
        hard: -1
  elasticsearch2:
    image: docker.elastic.co/elasticsearch/elasticsearch:7.10.0
    container_name: elasticsearch2
    networks:
      - pfm
    environment:
      - node.name=elasticsearch2
      - cluster.name=docker-cluster
      - discovery.seed_hosts=elasticsearch1
      - cluster.initial_master_nodes=elasticsearch1,elasticsearch2
      - bootstrap.memory_lock=true
      - "ES_JAVA_OPTS=-Xms512m -Xmx512m"
    ulimits:
      memlock:
        soft: -1
        hard: -1
```
**Kibana** has two relevant configurations for environment:
- ELASTICSEARCH_HOSTS. Here you can point to the URL where Elasticsearch is being served at.
- XPACK_ENCRYPTEDSAVEDOBJECTS_ENCRYPTIONKEY. This variable is used to encrypt alert objects, and therefore is recommended to be personal (so change it). It is also mandatory to initialize it to create alerts in Kibana.
```
  kibana:
    image: docker.elastic.co/kibana/kibana:7.10.0
    container_name: kibana
    ports:
     - "5601:5601"
    networks:
      - pfm
    environment:
      - ELASTICSEARCH_HOSTS=http://elasticsearch1:9200
      - XPACK_ENCRYPTEDSAVEDOBJECTS_ENCRYPTIONKEY=min32bytelongstrongencryptionkey
```
#### 3. Declare the network. 

Set it to true and change each ocurrence of "pfm" by your existing network if you prefer to use one you already have.
```
networks:
  pfm:
    external: false
```