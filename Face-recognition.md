# Original Project

<p align="center">
  <a href="https://sites.google.com/unesp.br/rasunespbauru/projetos/reconhecimento-facial">
    <img src="https://user-images.githubusercontent.com/72429343/124671552-07a56680-de8c-11eb-86b6-10722f58be71.png" alt="Face recognition logo" width="200" height="200">
  </a>
</p>

Face recognition project is an extension from [ReconhecimentoFacial2](https://github.com/lucasrs21/ReconhecimentoFacial2). The original project has the functionality to read the face using a camera connected to a device running the python program. Once you are registered in program dataset, it will be able to identify you with certain accuracy from the neural network training.

Information about installation and how to start can be found on original program GitHub.

***

# Project improvements

* MQTT server connection (with IP address and port) as a client using [Paho-MQTT](https://pypi.org/project/paho-mqtt/)
* Save facial readings results to grant (or not) access
* Send access information by MQTT (as a payload) to be stored in MySQL database (Node-red treatment)

## MQTT server connection

For the AIoTI project needs, we have to alter the file "ReconFace.py" inserting the main project library [Paho-MQTT](https://pypi.org/project/paho-mqtt/). This addition enables connection with a MQTT server as a client sending payloads containing the name, access status (allowing or denying).

When running the file it will try to connect to server setted on beginning of code.
```
mqttBroker ="000.000.00.0"
client = mqtt.Client("recon_face")
client.will_set('RAS/AIoTI/recon_face/status', payload="Offline_inex", qos=2)
client.connect(mqttBroker, port=1883)
```

### Initial configuration

* "mqttBroker" should be inserted the MQTT broker IP address.
* "client" identifies the client name, this name is used by broker to indentfy all the devices connected. 
* "client.will_set" defines a message to be send will the connection (caused by program interruption)
* "client.connect" the port need to be setted (or let standard port 1883 if you do not changes on server).

## Save facial readings

The original file does not save any facial reading, for our purpose the program need to save results, to create a list of results (with last 30 readings) giving program the authorized name (or unauthorized). Current progress give you the list mode.

The next code read list data and give you back the mode, the program send payload using MQTT and erase the list for next cycle.

```
if len(guess) == 30:
	guess_final = max(set(guess), key = guess.count)
	if guess_final == "desconhecido":
		client.publish('RAS/AIoTI/recon_face/access',"Nao Permitido")
		client.publish('RAS/AIoTI/recon_face/id',guess_final)
	else:
		client.publish('RAS/AIoTI/recon_face/access',"Permitido")
		client.publish('RAS/AIoTI/recon_face/id',guess_final)
	guess = []
```

### Suggestions

For better results from facial readings some implementations can be done, like change the way the program store information (for now program store 30 images, and will read de mode after this 30 results). For better results using the list system, weigths (program accuracy) can be applied to all itens, this may give you better results.

## Send access information by MQTT

After get the list mode, the program send the payload using the MQTT broker. Node-red will use the payload to save in MySQL server database