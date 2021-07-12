# The NODE-RED usage
## About NODE-RED
A quick explanation about the NODE-RED usage in this project:
Coding with NODE-RED is pretty similar to block-programming, therefore, in this section of the README of the project, we're going to explain what is called "Flow of the Project". Programming in blocks consists in, basically, linking one block of code to another, the same mecanic is used in NODE-RED, the difference is, pretty much, the name of the "blocks", witch would be "NODEs" in this case, the NODEs act as pieces of the code, when you link them you're basically setting up an event-driven trigger, that means NODE-RED consists in a low-code programming for event oriented applications (NODE-RED GitHub: https://github.com/node-red).
## Flows
A Flow is a group of NODEs linked to each other that, together, generate the equivalent of a code, witch means that they are linked in the right way, because there is an order that different "types" of NODEs must follow to archive a successfully Deploy, the usage of the NODEs used in this project will be explained later. 
## Deploy
One of the most attractive features of the NODE-RED is the possibility of collaborative coding, however, NODE-RED does not have a real time collaborative option and, in order to share your modifications in the Flow, the button "Deploy" must be used, it will save the modifications you've made and your co-workers will be able to see what was altered in the Flow, basically the button will compile the "code" (the Flow).
# Our Flows
In this project we used NODE-RED as a way of exchanging information between the outputs of the codes (Facial Recognition, 3D-Printer-Monitoring and People-Flow-Monitoring) and our database, the following topics consist of a detailed explanation of the flows.
## The Face Recognition Flow
The image below is a print of the "code" (the flow) "Facial Recognition".  
<p align="center">
    <img src="https://i.imgur.com/00OzDEi.png">
</p>
As you can see in the image above, the flow starts with an "link in" NODE, as the name sugests, it is used to "bring" the outputs of the code Facial Recognition to the flow in NODE-RED, the next NODE, "set.msg.topic", is a "change", it's used to change the topic of the "messages" that arrive through the link in NODE to, in our case, a more simplified topic, above the "change" NODE is an "function" NODE, witch was added in order to add the time that the outputs from the code (the ones "coming" throught the link-in NODE) were being writen in the database, then there is a "join" NODE, this one will join the "function" and "change" contends in the determinated way that is indicated in the NODE, the "template" NODE changes the coming contends of the "join" NODE to the format we wanted they to be writen in the database, the "trigger" NODE will delay the contends for 0.5 second, and, finally, the contends will be writen in the database with the node "mysql" (aioti), there are  also the "msg.payload" NODEs that were used to do the debugging of the flow.


In the image is possible to see a second flow, below the one explained in the paragraph above, witch uses the same "kind" of NODE and writes in the same database, the diference is, basically, it's utility, while the first flow writes about the person who is being identified, the second flow writes a log in the database, aobout the functioning time of the Recon Face Flow (When it starts and finishes running).

## The People-Flow-Monitoring Flow
The image below is a print of the "code" (the flow) "People-Flow-Monitoring".
<p align="center">
    <img src="https://i.imgur.com/bzLVDCh.png">
</p>
As you can see, when compared with the previous explained flow, this one uses the same types of NODEs, therefore, we're not going to explain each one of them this time. In the image the are two flows, the first one is used to write the outputs of the program in the database and the second one is used to write when the program started/stopped working in the database.

## The 3D-Printer-Monitoring Flow
The image below is a print of the "code" (the flow) "3D-Printer-Monitoring".
<p align="center">
    <img src="https://i.imgur.com/mGH3ZLm.png">
</p>
In this flow, again, we used the same types of NODEs, the first flow is used to write the outputs of the program in the database, while the second flow is used to write the time that the program started/stopped working in the database.

## About MQTT
The Message Queuing Telemetry Transport (MQTT) is a lightweight, publish-subscribe network protocol that transports messages between devices. The protocol usually runs over TCP/IP; however, any network protocol that provides ordered, lossless, bi-directional connections can support MQTT (in out case we used Mosquitto). It is designed for connections with remote locations where a "small code footprint" is required or the network bandwidth is limited. The protocol is an open OASIS standard and an ISO recommendation (ISO/IEC 20922). 

(Source: https://en.wikipedia.org/wiki/MQTT)  

## About Mosquitto
Eclipse Mosquitto is an open source (EPL/EDL licensed) message broker that implements the MQTT protocol versions 5.0, 3.1.1 and 3.1. Mosquitto is lightweight and is suitable for use on all devices from low power single board computers to full servers.The MQTT protocol provides a lightweight method of carrying out messaging using a publish/subscribe model. This makes it suitable for Internet of Things messaging such as with low power sensors or mobile devices such as phones, embedded computers or microcontrollers.

(Source: https://mosquitto.org/)
