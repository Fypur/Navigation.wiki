Here's how you can customize the PID.
Each wheel has it's own little PID, the formula to calculate the PWM pulse is
```
pwm = basePWM + kp * error + ki * accumulated_error + kd * derivative_error```
``basePWM`` is the PWM calculated to match the RPM using the linear regression in the google sheets.


Use the setkp, setki, setkd commands to setup servoing. The commands have this format:
```bash
setkp <wheel_id> <new_value>
```
The wheel ids can be frontleft, frontright, backright or backleft. Each wheel has it's own kp, ki and kd.

Here are some examples
```bash
setkp frontleft 0.4
setkp frontleft 0.4
setkp frontleft 0.4
```