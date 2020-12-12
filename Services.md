## Sensor
It is valid to understand it as a medical device. This service is a container that executes a Python 3.8 script. This script is creating an instance of a simulated biometric sensor, and then calling a function each 5 seconds that publish the data via MQTT to the Mosquitto container. 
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
As each container is sharing the same "pfm" network over Docker Compose, I am able to reference each service by its name inside of this network. That is why is enough to specify "mosquitto" instead of the broker url. The conventional port for MQTT protocol is the 1883. I want to keep alive the conection just about a minute when no sensor is publishing. The topic is whatever you may want to call it, in this case is "test". Then, paho library is used by creating an instance of client for MQTT service, and then configuring the conection with the previous defined parameters. Finally, a sensor instance comes to life.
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
## Eclipse Mosquitto MQTT Broker
This service is the central point where all the data from all the sensor live. When the sensor publish for the first time to the "test" topic, the topic is automatically created. This topic has the structure of a FIFO queue, where the first message to enter the topic is the first one to exit. The great advantage of having a MQTT broker in the architecture is to have a single point of access for all sensors data. This simplifies the structure and management of not only the services, but also the data pipeline. 

When the topic is receiving messages, it is posible to start sending them to the subscribed services. In Healtek, at the moment, NiFi is the suscriber of the topic, but the flexibility of having a broker is to have the chance to suscribe as many services as needed at any time, and the broker will take care of sending them the data by itself. 

Mosquitto has been chosen because is very light weight and suitable for use on all devices from low power single board computers to full servers, while being simple to use and having a high number of possible configurations.

[Check the official Eclipse Mosquitto Documentation](https://mosquitto.org/documentation/)

## Apache NiFi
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

### Template processors
Talking about Healtek, NiFi takes part when the Mosquitto broker "test" topic is available to be subscribed from. The main tasks for NiFi to accomplish are:

#### 1. Ingest the data with an MQTT connector.
#### 2. Modify the data. The changes to be made to each of the messages consumed are:
- Cut out the cpu usage parameter. We are not interested in consuming storage space (and money) by saving unnecessary bytes.
- Change the name of each of the values. Explicit > implicit. Let's make the parameters name representative enough for business people to understand.
- Change the date format. This is key, because if the format is compliant with the one specified by Elasticseach, we can avoid creating the index by hand by taking advantage of the dynamic mapping of parameters types. If we would had left the date format with separated by dashes, Elasticseach would have interpreted it as string type, making it impossible to create visualizations and alerts, as it is a key parameter for such tasks.
#### 3. Write the data to Elasticsearch.
## Elasticseach Cluster
## Kibana
## Docker Compose
### YML file