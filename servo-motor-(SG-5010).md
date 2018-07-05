# SG-5010
[데이터 시트](http://www.geelmed.com/documents/products/producto_000000418DOC.pdf?d=1431189324)

# 하드웨어

## 펄스폭 및 주기
    - 펄스 폭 : 600-2400 µs
    - 펄스 주기 : 20 ms
## 연결법
    - 빨간선 : 5V  (라즈베리파이 GPIO.2번핀)
    - 갈색선 : GND (라즈베리파이 GPIO.6번핀)
    - 주황선 : PWM (모터 제어선, **BCM_pin 17 & 27**에 설정하였습니다.)  (라즈베리파이 **GPIO 11번 & 13번핀**)

## 속도
    - 5V 기준 : 60도 이동 > 0.17초 가량

# 코드
- 기본적인 동작 코드는 [여기](https://github.com/DaewoongP/dw/blob/master/device/servo.py)참조.
'`' python
    import RPi.GPIO as GPIO  - GPIO 사용시 필요한 import
    GPIO.setmode(GPIO.BCM)
    tiltPin = 17  - BCM 17번, (라즈베리파이 11번핀)
    panPin = 27  - BCM 17번, (라즈베리파이 11번핀)  =>terminal에서 $gpio readall 참조
    SG_freq = 50  - 주파수 설정

    GPIO.setup(tiltPin, GPIO.OUT)  - tilt 출력핀으로 설정
    GPIO.setup(panPin, GPIO.OUT)  - pan 출력핀으로 설정
    GPIO.setwarnings(False)  - gpio warning이 안뜨게 설정 (잘 안먹히는 경우가 많음. 생략가능)

    tilt = GPIO.PWM(tiltPin, SG_freq)  - PWM 인스턴스 생성
    pan = GPIO.PWM(panPin, SG_freq)  - PWM 인스턴스 생성

    tilt_angle = 90  *초기값
    pan_angle = 90  *초기값

    tilt.start(7.5)  *초기값
    pan.start(7.5)  *초기값

    pwm.ChangeDutyCycle(servo_duty) - __서보모터 동작 구문__
'`'

## servo_duty 계산법
    - servo_duty = (1/20) * __servo_angle__ + 2 (식계산은 직접 노가다 하는 수밖에 없는것 같다.)
    - 따라서 servo_duty 는 최소2 에서 최대12의 값을 가질 수 있다.
        * servo_duty가 2에서 0° 12에서 180° (7.5에서 90°를 가진다.)
<h1>This is code</h1>