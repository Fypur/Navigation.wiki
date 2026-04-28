# PID
Each wheel has it's own little PID, the formula to calculate the PWM pulse is
```
pwm = basePWM + kp * error + ki * accumulated_error + kd * derivative_error
```

``basePWM`` is the PWM calculated to match the RPM using the linear regression in the google sheets.

## Customizing the parameters

Use the ``setkp``, ``setki``, ``setkd`` commands to setup servoing. The commands have this format:
```bash
setkp <wheel_id> <new_value>
```
The wheel ids can be frontleft, frontright, backright or backleft. Each wheel has it's own kp, ki and kd.

Here are some examples
```bash
setkp frontleft 0.4
setkd backright 2.9
setki backleft 1.2
```

## Visualization
If your machine is running linux (or you're running WSL2), you can run the asserv visualization node to visualize the encoders output compared to the command.

```bash
ros2 run visualization asserv
```