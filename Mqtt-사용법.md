## Mosquitto 설치
```shell
sudo apt-get update
sudo apt-get install mosquitto
sudo apt-get install mosquitto-clients
```

# Paho-Mqtt Python
## Paho-Mqtt 설치

```shell
pip3 install paho-mqtt
```

## 브로커에 연결
```python
import paho.mqtt.client as paho

def on_connect(client, useredata, flags, rc):
    print("CONNAK received with code %d." % (rc))

client = paho.Client()
client.on_connect = on_connect
client.connect("broker.mqttdashboard.com", 1883)
```

This creates a client instance using the default parameters, assigns a callback to be called once a successful connection has occurred, and starts the connection.

The Client() constructor has some optional parameters