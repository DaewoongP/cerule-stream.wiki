- red line => 5V (GPIO.2)
- brown line => GND (GPIO.6)
- orange line => PWM (BCM_pin 17 & 27) => (GPIO 11 & 13)

GPIO.PWM(BCM, (frequency))

duty_cycle = pulsewidth / period = pulsewidth * frequency

(SG-5010 => Pulse Width: 600-2400 µs / Pulse cycle: 20 ms)

servo_duty = (1/18) * servo_angle + 2
(servo_duty => 2(or 3) ~ 12) center is 7.5;

pwm.ChangeDutyCycle(servo_duty)
