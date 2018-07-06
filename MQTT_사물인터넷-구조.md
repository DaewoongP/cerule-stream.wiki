# MQTT(MQ telemetry Transport)
IBM이 만든 **프로토콜**로서 현재는 **오픈소스**로 개발이 진행되고 있다.

[참고 링크](https://www.eclipse.org/paho/clients/python/docs/)

## MQTT에 대한 기본적인 설명

### MQTT의 장점
**MQTT**는 경량 프로토콜 이므로 **네트워크 대역폭이 좁고 신뢰성이 낮은 환경에서도 동작**하며,

메세지 크기와 프로토콜 구조가 간단하여 디바이스 CPU 또는 메모리 등의 하드웨어 자원이 **한정적인 환경에서도 동작**한다.

>한마디로 IoT에 딱 들어맞는 프로토콜이라고 할 수 있다.


### Broker, Publisher, Subscriber

**MQTT**는 Publish/Subscribe 모델의 1 : N (1 대 다수) 통신을 할 수 있는 프로토콜이다.
그 형태는 다음과 같다.

| Publisher | Broker | Subscriber |
|:---------:|:-----------:|:----------:|
|   발행자  |    브로커   |   구독자   |
| 메세지 송신 | 통신 중계 | 메세지 수신 |

메세지 송수신에는 **topic(토픽)** 이라는 주소가 있어,
각 클라이언트는 이주소를 통하여 서로 송수신한다.
>클라이언트 = Subscriber, Publisher 를 통칭.


### MQTT 통신 구조
1. **Broker**는 각 클라이언트가 접속 할때까지 대기한다.

2. **Subscriber**들은 **Broker**에 접속하여 자신이 구독하고 싶은
    토픽 명을 전달한다. : *이것을 구독이라고 한다.*

3. **Publisher**는 **Broker**에 접속하여 메세지를 전송한다. : *이것을 발행이라고 한다.*

4. **Publisher**가 보내고 싶은 토픽에 맞춰 메세지를 전달하면
    그 토픽에 맞는 **Subscriber**들에게 **Broker**가 메세지를 전달한다.

**같은 토픽에 구독자가 여러명 있을 경우에는 그 토픽을 구독한 모든 구독자에게 메세지를 전달한다.**


### Topic(토픽)
토픽은 계층 구조로 되어 있다.

**'#'** 과 **'+'** 기호를 사용하여 복수의 토픽을 지정 가능하다.

예를 들어,
```
room1~4까지의 온도센서 값
/sensor/temperature/room1
/sensor/temperature/room2
/sensor/temperature/room3
/sensor/temperature/room4
```
```
room1~4까지의 습도 값
/sensor/humidity/room1
/sensor/humidity/room2
/sensor/humidity/room3
/sensor/humidity/room4
```
>위의 설정과 같다면 다음과 같이 토픽 지정이 가능하다.
```
room1의 온도센서 값
/sensor/temperature/room1
```
```
모든 room의 온도 값
/sensor/temperature/#
```
```
room2의 모든 센서(온도, 습도) 값
/sensor/+/room2
```
이와 같이 **복수의 디바이스** 또는 **복수의 값들**을 통신할 수 있도록 지원한다.



# mosquitto

**MQTT broker**에는 여러가지가 있는데 우리 프로젝트는 그 중 mosquitto를 사용하며,
다음 표와 같이 QoS, Retain, Will, Clean session을 모두 지원 하기 때문에 그에대한 설명을 아래에 서술하겠다.

[Publish의 QoS, Retain등 설명 페이지](https://www.hivemq.com/blog/mqtt-essentials-part-4-mqtt-publish-subscribe-unsubscribe)

| QoS | Retain | Will | Clean session |
|:---------:|:-----------:|:----------:|:--------:|
| 0, 1, 2 | 지원 | 지원 | 지원 |



## QoS(Quality of Service)

네트워크 분야에서 **QoS**는 통신 회선의 품질 보증을 뜻한다.

QoS에는 세 가지 레벨이 존재 하고(0, 1, 2),

**Publisher와 Broker**구간, **Broker와 Subscriber**구간 으로 나누어서 정의 하고 *비동기*로 동작한다.

**Publisher와 Broker**구간에서 주고 받는 **QoS** 보다,
**Broker와 Subscriber**구간이 더 낮은 **QoS** 일경우, **Broker와 Subscriber**구간의 QoS는 지정된 값보다 떨어지게 된다.


### QoS 0
**QoS 0** 는 **최대 1회** 전송이다.

다음 표를 보면

| Publisher |  Broker | Subscriber |
|:---------:|:-----------:|:----------:|
| 메세지 송신 | 통신 중계 | 메세지 수신 |

**Publisher**에서 메세지를 **Broker**에게 보내면 어떤 상황이 있더라도 ***1회*** 전송한다.

이때 당연하게도 메세지는 도착하거나 도착하지 않을 수도 있다.

>그리고, 코드에서 qos 설정을 따로 하지 않는다면 기본 default 값은 0으로 설정된다.


### QoS 1
**QoS 1** 은 **최소 1회** 전송이다.

**Publisher**에서 메세지를 **Broker**에게 보내면 **Broker**에서 응답 메세지를 전송한다.

그 응답 메세지가 확인되지 않거나 문제가 발생하면, **Broker**는 이중으로 메세지를 수신, 송신하게 된다.


### QoS 2
**QoS 2** 은 **정확하게 1회** 전송이다.

**QoS 1**전송에서 중복된 메세지를 전송하지 않도록 한다.

>QoS는 통상 0, 반드시 전송해야 할 메세지가 있을 때만 QoS 1 또는 2를 이용하도록 하여 QoS 1,2 로부터 생기는 네트워크 부하를 낮출 수 있다.

```
publish의 경우 코드.
client.publish(“encyclopedia/temperature”, str(temperature), qos=1)
```

```
subscribe의 경우 코드.
client.subscribe(“encyclopedia/#”, qos=1)
```

```
다음 코드에서 토픽, QoS의 설정된 값, 메세지(페이로드)를 확인 가능하다.
def on_message(client, userdata, msg):
    print(msg.topic + " " + str(msg.qos) + " " + str(msg.payload))
```


## Retain

본래 **Subscriber**는 구독 후에 발행된 메세지만 수신 가능하다.

하지만 **Publisher**가 **Retain Flag**가 설정된 메세지를 발행한 경우, 구독 직후 바로 메세지 수신이 가능하다.

다음은 **publsiher**가 retain시 필요한 코드를 나타냅니다. 하지만 아직 **확인된 코드가 아니며**
- [x] 코드 실행이 확인 될시 아래의 체크 박스에 체크가 활성화 됩니다.
```
client.publish(“encyclopedia/temperature”, str(temperature), qos=2, retain = True)
```



## Will

**Will**은 Broker의 I/O 에러 또는 네트워크 장애 들에 의해 예기치 않게 **Publisher와 Broker**의 연결이 끊기는 경우가 있다.

Will은 이때 **Broker가 Subscriber**에게 전송할 메세지를 정의하는 구조이다.

연결에 문제가 있을때 **Broker**는 **Publisher**가 미리 정해놓은 메세지를 전송하게 된다.

>Will 메세지는 Publisher가 DICONNECT 메세지를 사용하여 명시적으로 연결을 끊을 때는 전송되지 않는다.

다음은 미리 전송할 메세지를 **will**로 설정하는 코드이다.
```python
will_set(topic, payload=None, qos=0, retain=False)
```


## MQTT_client()

**client()**코드에는 설정이 여러개가 있다.

기본적인 코드 설정 :

```python
Client(client_id="", clean_session=True, userdata=None, protocol=MQTTv311, transport="tcp")
```

## client_id

**client_id**는 위와같이 설정하지 않으면 **랜덤**으로 자동 생성된다.

다른 아이디로 설정할 수 있으며 우선사항은 아니다.


## Clean session

**Clean session**는 **Subscriber**가 구독한 상태를 **Broker**가 유지할지 지정한다.

**Subscriber**기 CONNECT 메세지로 접속할때 **Clean session flag**에 '0/1'을 설정한다. (0 : 세션 유지 / 1 : 세션 해제)

**Clean session** '0' 일경우, **Broker**는 **Subscriber**가 연결을 끊은 후에도 구독 정보를 유지한다.

구독하고 있는 토픽에 'QoS 1', 'QoS 2' 메세지가 발행된 경우, 메세지를 저장했다가 **Subscriber**가 재접속시 배포한다.

반대로 **Clean session** '1' 일경우, **Broker**는 유지하고 있던 클라이언트 정보를 깨끗이(clean) 파기한다.

>접속 할때와 접속 끊길때 두 부분에서 모든 정보를 파기한다.


## userdata

**callback**시 userdata 매개변수로 전달되는 데이터이다.

나중에 **user_data_set()** 함수로 변경될 수도 있다.


## protocol

말그대로 **mqtt의 protocol**을 설정하는 코드이다.

**MQTTv31** 또는 **MQTTv311** 중 하나를 선택하여 적으면 된다.


## transport

**전송 프로토콜**을 지정하는 코드이다.

"tcp"
