Let's be honest. This is a demo. There is a lot of room for improvement. But that is what makes it work, keep learning, keep improving and adapting the product for new needs and requirements. Here is a comprehensive list of the next Healtek implementations:

- Securing the data from sources to consumption. Healtek is considered a [medical device](https://www.who.int/medical_devices/full_deffinition/en/), which is tied to strong regulations. In any case, medical data is very sensitive, and therefore is highly regulated. It is more than mandatory to have encrypted (at rest and transport), protected data, and role-based accesses end to end. The current architecture makes it possible.

- Use real sensors. A RaspberryPi 4 would allow a nice learning curve as it can run Python/paho which have been used in Healtek.

- Use concurrent patients and manage their id's and alerts separately. I have been using a single patient, which simplifies a lot the pipeline. A Kafka service would be useful to manage realtime data and separate data for each of the patients. A solution is to publish the messages a to topic named with the value of the patient id, isolating the data from each patient. Then, create a Elasticsearch index for each topic.

- Use Kubernetes as an orchestrator. This has some advantages in terms in scalability and application management features ([Check Kubernetes Documentation](https://kubernetes.io/docs/home/)).

- Use Docker volumes to persist the NiFi template, configuration files, and the alerts and dashboards created in Kibana.

- Enrich the data. I could add geo location data for each message, and enrich them with other sources. Then, write them to an analytics-oriented database such a [Druid](https://druid.apache.org/) and create reports with [Superset](https://superset.apache.org/).

- For more complex aggregations I could use [Spark](https://spark.apache.org/) jobs for analytics/machine learning, and [Apache Flink](https://flink.apache.org/) for real-time data processing.