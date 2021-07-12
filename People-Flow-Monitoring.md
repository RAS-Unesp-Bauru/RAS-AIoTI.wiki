# [People Flow Monitoring](https://github.com/FabricioAmoroso/People-Flow-Monitoring)

<p align="center">
<img width="200" alt="Artboard 1LogoFluxo-Roxo" src="https://user-images.githubusercontent.com/72429343/125141658-096d6500-e0ec-11eb-8553-aaa9b29a0758.png">
</p>


# Introduction

The following project has the purpose of monitoring indoor environments, in order to register the people flow. The original code was modified and simplified to attend the necessities of the students/members of IEEE UNESP Bauru and RAS UNESP Bauru. The heatmap and the video recorder were removed, and only the YOLOv5's Real Time People Counting was kept.  In the AIoTI project, the objective/porpouse of monitoring people flow its to have a counter of how many people pass through the student branch room or how many were inside teh place in a specific time of the day.

# Project improvements

* MQTT server connection (with IP address and port) as a client using [Paho-MQTT](https://pypi.org/project/paho-mqtt/)
* Send the main data of number of people by MQTT (as a payload) to be stored in MySQL database (Node-red treatment)
* Send status information of the project running by MQTT (as a payload) to be stored in MySQL database (Node-red treatment)

# How it works

The main code is the 'distanciamento.py', and is in charge of starting the Real Time People Counting.  
* Real Time People Counting: Keeps a real time detection of how many people there are in the monitored environment (in the camera view).  

This project is one of the three codes that we use to send data via a MQTT network using the paho-mqtt library.
First it is necessary to set up the MQTT connection with the Broker's IP and port (in this case the Broker was stationed in a Raspberry Pi).

```
import paho.mqtt.client as mqtt
import paho.mqtt.publish as pub
mqttBroker ="000.000.00.0"
client = mqtt.Client("client_name")
client.connect(mqttBroker, port=0000)
client.will_set('RAS/AIoTI/People_flow/status', payload="Encerrado", qos=0)
```
The following code line is responsible to indicate the status of the program:

```
client.publish("RAS/AIoTI/People_flow/status", "Iniciado") 
```
And to send the number of detected people (variable "det"), publishing only in the specified topic using the following lines:

```
localtime = time.asctime(time.localtime(time.time()))
client.publish("RAS/AIoTI/People_flow/num", len(det))
client.publish("RAS/AIoTI/People_flow/acesso", localtime)
```

