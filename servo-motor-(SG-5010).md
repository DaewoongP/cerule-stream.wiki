- red line => 5V (GPIO.2)
- brown line => GND (GPIO.6)
- orange line => PWM (BCM_pin 17 & 27) => (GPIO 11 & 13)

GPIO.PWM(BCM, (frequency))

duty_cycle = pulsewidth / period = pulsewidth * frequency

(SG-5010 => Pulse Width: 600-2400 µs / Pulse cycle: 20 ms)

servo_duty = (1/20) * servo_angle + 3
(servo_duty => 3 ~ 12) center is 7.5;

pwm.ChangeDutyCycle(servo_duty)

- [SG5010 데이터시트](http://www.geelmed.com/documents/products/producto_000000418DOC.pdf?d=1431189324)