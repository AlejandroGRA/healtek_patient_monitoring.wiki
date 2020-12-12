## Overview

With the previous business requirements in mind, the ideal architecture must achieve them in the most efficient, efective way. At this point, let see an overview of the proposed solution:
[![Architecture.png](https://i.postimg.cc/x16Hd2DR/Architecture.png)](https://postimg.cc/XryX2tvG)
In this image, each logo represents a Docker container, and each container is a service defined in the docker-compose.yml of the file. Let's see what is the purpose of each one.

## Services main funcionalities

- **Sensor**. The sensor is a container simulating a biometric sensor reading the data directly from the patient's body. This sensor is publishing data with the IoT widely used MQTT protocol. This sensor is programmed in Python 3.8 and uses the Paho library to publish to the MQTT Mosquitto broker.
- **MQTT Broker**. This container is in charge of centralizing all the sensor data, and host the topics where the sensors are publishing. These topics can then send the sensor data to all the subcribed services.
- **Apache NiFi**. NiFi is the central point of the architecture and where the data ingestion, transformation and loading happens. It ingests the data from the MQTT Broker, makes transformations in the data and then writes it into the Elasticseach cluster.
- **Elasticsearch Cluster**. This cluster persist the data received from NiFi in an index available to be queried. The cluster contains two nodes, and the index created is dinamically maped during the first data input.
- **Kibana**. Kibana is the consume layer of the solution, and relies on the Elasticsearch cluster. Kibana provides a wide range of services, although the current state of Healtek takes advantage primarly of alerts and actions, and dashboards (visualizations).
- **Docker compose**. Is the main orchestrator of the application, saving development time when running, stoping and configuring environment variables for each of the services. Its .yml file provides a single point of configuration for all the services, saving developing time otherwise wasted by having to run and configure each container separately.

 Each of the services are described in more detail in the Services page of this Wiki.

## Architecture vs requirements

Now let's justify the use of these services adressing it from business requirements perspective, and see how they fit in the overall solution:

- The solution must be flexible to add new data sources to the pipeline on demand, making it possible to enrich data if neccesary.
- The technologies used should allow to process data in real-time.
- Send alerts to the interested parties based on metrics calculated in real-time over data.
- The data must be persisted, and accesible to be consumed in form of visualizations.
- Persisted data have to be available to query.
- It has to be a way to perform predictions based on the stored data.