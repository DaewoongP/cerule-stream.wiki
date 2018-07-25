- [x] SG-90이 도착하여 코드 수정, 이 페이지 수정 하면 체크 표시.
# SG-90
[데이터 시트](http://www.ee.ic.ac.uk/pcheung/teaching/DE1_EE/stores/sg90_datasheet.pdf)


# 하드웨어

## 펄스폭 및 주기

- 펄스 폭 : 1 ~ 2 ms
- 펄스 주기 : 20 ms

## 연결법
- 빨간선 : 5V  (라즈베리파이 **GPIO.2번핀**)
- 갈색선 : GND (라즈베리파이 **GPIO.6번핀**)
- 주황선 : PWM (모터 제어선, BCM_pin 17 & 27에 설정하였습니다.)  (라즈베리파이 **GPIO 11번 & 13번핀**)

## 속도
    - 6V 기준 : 60도 이동 > 0.1 초 가량
    - 5V 기준 : 60도 이동 > 0.11 초 가량

# 코드
- 기본적인 동작 코드는 [여기](https://github.com/DaewoongP/dw/blob/master/device/servo.py)참조.
``` python
import RPi.GPIO as GPIO
import time
GPIO.setmode(GPIO.BCM)
tiltpin = 17
panpin = 27
SG_freq = 50

GPIO.setup(tiltpin, GPIO.OUT)
GPIO.setup(panpin, GPIO.OUT)
GPIO.setwarnings(False)

tilt = GPIO.PWM(tiltpin, SG_freq)
pan = GPIO.PWM(panpin, SG_freq)

tilt.start(6.5)
pan.start(6.5)

while(1):
    tilt.ChangeDutyCycle(11) # 12 ~ 7 => (degree)[-20 ~ 80] center = 11
    pan.ChangeDutyCycle(7) # 3 ~ 11 => (deg)[-80 ~ 80] center = 7
    break
```

## servo_duty 계산법
- servo_duty = (angle/18)+2 (식계산은 직접 노가다 하는 수밖에 없는것 같다.)
- 따라서 servo_duty 는 **최소2** 에서 **최대12**의 값을 가질 수 있다.
- tilt의 경우 -20 ~ 80도 까지 돌리는게 좋아보이며 (원한다면 뒤로 넘어가는것도 가능. 그러나 불필요 할것같다.)
pan의 경우는 -80 ~ 80도 까지 돌리는것이 좋다.
- tilt => 12 ~ 7 (deg)**-20 ~ 80**
- pan => 3 ~ 11 (deg)**-80 ~ 80**
***
