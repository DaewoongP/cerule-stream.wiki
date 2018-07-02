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
클래스 인스턴스를 만든후에 연결이 성공하면 불러올 함수를 할당한 후 연결을 시작한다. 

**Client()** 생성자는 다음과 같은 매개변수를 가진다:
```python
client.connect(host="localhost", port=1883, keepalive=60, bind_address="")
```

## 연결 유지하기
클라이언트가 연결된 후에, 클라이언트와 브로커 사이에 네트워크 트래픽은 반드시 처리되어야한다. 트래픽 처리는 두가지 방법 중 하나를 통해서 이루어진다.  

**client.loop_forever()** 는 동기식으로 네트워크 트래픽을 처리하고 필요하다면 자동으로 재연결을 시도한다. 이 함수는 받은 메시지만을 처리하거나 하나의 브로커만을 수신할때 유용하다.

**client.loop_start()**는 네트워크 트래픽을 처리하기위해 백그라운드 스레드로 실행된다. 이 함수는 프로그램 내에서 다른 작업을 병행할 경우 유용하다. 이 함수는 백그라운드 스레드를 끝내는 **client.loop_stop()** 함수와 함께 사용한다.

## 발행(Publish)
```python
import paho.mqtt.client as paho
import time
 
def on_publish(client, userdata, mid):
    print("mid: "+str(mid))
 
client = paho.Client()
client.on_publish = on_publish
client.connect(“broker.mqttdashboard.com”, 1883)
client.loop_start()
 
while True:
    temperature = read_from_imaginary_thermometer()
    (rc, mid) = client.publish(“encyclopedia/temperature”, str(temperature), qos=1)
    time.sleep(30)
```
이 예제는 센서와 어떻게 통신하고 데이터를 발신하는지 보여준다. 클라이언트가 생성되고, publish 콜백을 설정한 후, 브로커에 연결하고 백그라운드 스레드로 실행한다. 그 후에 매 30초마다 가상의 온도계에서 데이터를 읽고 데이터를 "encyclopedia/temperature" 토픽으로 발송한다. 메세지의 QoS 값은 qos 매개변수로 조절할수있다. 이 예제의 페이로드는 "str(temperature)"로 선택했지만, 페이로드를 설정하지 않았을 경우, 0-byte 길이의 페이로드가 보내진다.

**publish()**는 보내진 메세지의 아이디와 함수의 반환값을 튜플로 반환한다. 메세지 아이디는 on_publish 콜백에서 어떤 특정한 메세지가 보내졌는지 확인할수 있게한다. 클라이언트는 Qos가 0일 때 조차 , 모든 메세지에 내부적으로 메시지 아이디를 할당한다. 
