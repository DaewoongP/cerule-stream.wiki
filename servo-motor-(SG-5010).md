- red line => 5V
- brown line => GND
- orange line => PWM (GPIO 17 & GPIO 27)

GPIO.PWM(BCM, (frequency))

duty_cycle = pulsewidth / period = pulsewidth * frequency

(SG-5010 => Pulse Width: 600-2400 µs / Pulse cycle: 20 ms)

servo_duty = (1/18) * servo_angle + 2
(servo_duty => 2(or 3) ~ 12)

pwm.ChangeDutyCycle(servo_duty)
