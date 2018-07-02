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

# mqtt

현재 개발 중인 클라이언트의 버전에 따라 **publish()** 함수로부터 다른 결과값을 리턴한다. 

```python
msg_info = client.publish(...)
if msg_info.is_published() == False:
    print("Message is not yet published.")

# 메세지가 발행되기 전까지 블락된다.
msg_info.wait_for_publsih()
```

발행되는 메세지 별로 개별적인 콜백을 등록한다.  

```python
client.publish(..., callback=on_publish_msg)
```


# 수신 (Subscribe)

 토픽을 수신하기 위해서 밑의 예제와 같이 사용한다.
 ```python
 import paho.mqtt.client as paho

 def on_subscribe(client, userdata, mid, granted_qos):
    print("Subscribed: " + str(mid) + " " + str(granted_qos))

def on_message(client, userdata, msg):
    print(msg.topic + " " + str(msg.qos) + " " + str(msg.payload))

client =paho.Client()
client.on_subscribe = on_subscribe
client.on_message = on_message
client.connect(“broker.mqttdashboard.com”, 1883)
client.subscribe(“encyclopedia/#”, qos=1)
 
client.loop_forever()
 ```

이번 예제에서 on_subscribe 와 on_message 콜백이 소개되었다. `on_subscribe` 함수는 브로커가 수신 요청에 대해 응답했을 때 실행된다. granted_qos 매개변수는 브로커가 보낸 QoS Code에 대한 리스트를 포함한다. `on_message` 함수는 각각의 메세지를 받을 때마다 실행되며 `msg` 변수는 topic, payload, qos, ratin 과 mid를 가지고 있는 MQTTMessage 클래스이다. `client.loop_forever`를 호출했을 때의 의미는 프로그램을 종료할 때까지 수신되는 메시지 정보만을 출력하겠다는 뜻이다.

위의 예제에서 `client.subscribe()`함수의 호출은 `client.Connect()` 함수 뒤에 바로 따라온다.  

In this example, the call to client.subscribe() comes immediately after the call to client.connect(). Whilst this is valid, with a non-durable client the subscription will not be renewed if the connection to the broker drops and is renewed. It is suggested that for simple programs like this, putting the call to subscribe() in the on_connect callback will ensure that the subscription is renewed for each reconnection.

수신 함수는 3가지 유형이 있다.

### 문자열과 숫자

```python
subscribe("my/topic", qos=2)
```

topic: 수신할 특정 토픽에 대한 문자열
qos: 수신할 토픽에 대한 QoS. 기본값은 0

### 문자열과 숫자의 튜플

```python
subscribe(("my/topic", 1))
```

topic: (topic, qos)의 튜플. 튜플 안에 토픽과 qos가 둘 다 존재해야한다.

### 문자열과 숫자의 튜플들의 리스트

```python
subscribe([("my/topic", 0), ("another/topic", 2)])
```

## 토픽메시지당 콜백 할당

특정한 토픽 패턴을 가진 메시지에 대해 개별적인 콜백을 등록할수있다. 예를 들어  “encyclopedia/#” 토픽을 수신할 수 있지만 “encyclopedia/+/value”와 같은 형식을 가진 메시지에만 콜백 함수를 등록하고 싶다면 아래와 같이 할수 있다.


```python
client.subscribe(“encyclopedia/#”)
client.message_callback_add(“encyclopedia/+/value”, on_message_value)
```

`on_message_value` 함수는 앞에서 언급했던 메세지 콜백들과 동일한 형식을 가진다.

## 수신 취소

수신을 취소하기 위해서 다음과 같이 함수르 호출한다.

```python
client.unscribe(topic)
```

토픽은 문자열이거나 문자열의 리스트일 수 있다.

`on_unscribe` 콜백은 다음과 같다.

```python
on_unscribe(client, userdata, mid) 
```

## 연결 끊기

```python
client.disconnect()
```

```python
on_disconnect(client, userdata, rc)
```

rc 매개변수는 연결 해체가 의도한 것인지(rc=0, 함수 호출뒤에) 아니면 다른 이유가 있는 것(rc=1)인지 가르킨다.


## 참조
[paho.mqtt.python 예제](https://github.com/eclipse/paho.mqtt.python/tree/master/examples)
[intro...?](http://www.steves-internet-guide.com/into-mqtt-python-client/)
[토이 프로젝트](https://m.blog.naver.com/endearment/221184563503)