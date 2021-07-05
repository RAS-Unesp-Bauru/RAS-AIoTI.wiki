# Original Project
Face recognition project is an extension from [ReconhecimentoFacial2](https://github.com/lucasrs21/ReconhecimentoFacial2). The original project has the functionality to read the face using a camera connected to a device running the python program. Once you are registered in program dataset, it will be able to identify the person with certain accuracy from the neural network training.

Information about installation and how to start can be found on original program GitHub.

***

# Project Changes

For AIoTI needs we have to alter the file "ReconFace.py" inserting the main project library [Paho-MQTT](https://pypi.org/project/paho-mqtt/). This addition enables connection with a MQTT server as a client sending payloads containing the name and access status (allowing or denying)