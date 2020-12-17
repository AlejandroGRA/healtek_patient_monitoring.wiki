## Context

I began Healtek as a final project for my [Big Data Architecture Master at KSchool](https://kschool.com/cursos/master-en-big-data-architecture-streaming/).

It has not been an easy ride. To begin with, this was my first approach to meet the requirements:

[![Propuesto.png](https://i.postimg.cc/MG5MPHQ7/Propuesto.png)](https://postimg.cc/CZZxdFJ5)

Well, it is not a bad perspective (except the _not very clear_ visualization technologies) but reality did not wait to show me that what I had been thinking might not be the way to go for me.

This is what I have end up doing:

[![Architecture.png](https://i.postimg.cc/x16Hd2DR/Architecture.png)](https://postimg.cc/XryX2tvG) 

## Why I changed my architecture _on the fly_

I began this project on 28 September of 2020 and finished on 10 December of 2020.

I had two major limitations:

1. **Time**. I know it is a common issue, but when you are _more than_ fulltime technology consultant and on top of that you are studying Computer Science Degree while maintaining a healthy relationship with your loved ones, time is a golden asset. No time is wasted, but taking a break sometimes is mandatory too.

2. **Windows 10**. 
- I ignored how bad Docker behaves on Windows, until I tried to launch six containers with Docker Compose from PowerShell. At first I thought that not setting up a Linux virtual machine for the project but instead launching it directly on my host machine would allow me to use all my RAM and CPU resources, expanding the available space to create a bigger application. I was wrong. Docker was lagging badly, I tried several solutions to optimize it, but time was running. I ended up setting a Ubuntu 20.4 virtual machine in VirtualBox. At this point, Windows 10 had had a determinant impact on my final solution. I had to be very picky with the technologies.
- Some of the containers I thought of including in the architecture gave me trouble (because of Windows). For instance, all images that I tried for Impala failed, but also some Hadoop clusters, and I had little time for debugging, so I saw potential in using Elasticsearch with Kibana and it worked fine.

## What I have learned

I have hit every stone on my way. Every step was blocking, but I was grateful for each one of those difficulties, as they have made me a better professional. It is part of the job:

- The sensor messages were not appearing at the Mosquitto MQTT Broker. The sensor was working fine, so why are they not arriving? Well, I was very concerned (to be polite). Let I specified the Mosquitto network to be "host" and it worked! I was so happy, apparently I had to use the host network to make the port accesible to the container.

- NiFi was not retrieving message from the MQTT broker topic. I was sure the processor was perfectly configured. And it was. This was the point were I spent two days figuring out why it was not working. The uri and port is correct! I am receiving messages in the topic! So I tried to create a Docker network and set its value to the sensor, Mosquitto and NiFi. And it worked. This is when I learned about Docker networks.

- Impala, HDFS, and other containers were not running correctly and I didn't have time for debugging. I had to find another solution for the same problem, and cross my fingers to be able to run it on Windows (because I wanted to use all my machine resources). This is were I learned about ElasticStack (ELK) and it blew my mind, this solution was fast, with lots of features and most importantly, it was running on windows. Basically I had to think in a new solution against the clock.

- Running the every container one by one manually each time I wanted to run the application was draining my time. So it was the perfect time to setup a Docker Compose file to lauch and configure all of them at once. This is when I learned Docker Compose.

- Launching all the containers at once was making Docker so slow on Windows. It was so slow that the services were not even accesible from a browser (NiFi nor Kibana). At this point I set up a Ubuntu virtual machine (as described previously), but I had all my architecture re-done because of Windows and I had to move on with what I had. If I had set up the virtual machine from the beginning, the architecture would have been very similar from what I thought at the beggining.

- Elasticsearch were not recognizing the time as a date type, which block me to use all Kibana functionalities. I spent a whole day learning about dynamic mapping in Elasticseach and date-formatting.

- It was not trivial to modify the date format from NiFi. I learned lots about json transformations in NiFi to make it work.

- The alerts accounts were not being properly set in Elasticsearch. I spent several hours debugging my configuration file in order to set a Slack and Outlook accounts for Elasticsearch alerts. It is necessary to mount a volume in Docker to sync the Elasticsearch keystore and initialize the accounts within the Docker Compose file. But I found that Kibana allows it to do it directly from the interface. I learned about Kibana and its current functionality at this point.