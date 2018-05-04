# Programming Reference: Channels

The channels specify the outputs of the arduino. Thes can be simple digital pins or PWM Servo Controllers

### Channels.h
This is the base class that all channels should inherit from. This should never be directly used

### ChannelLigh.h
This is the simplest form of channel. It will switch a digital pin on/off

### ChannelPwm_Base.h
Use this channel type as a base if you are using the Adafruit_PWMServoDriver library as an output.It can be used directly, but reccomend inheriting from it instead

### ChannelPwmLightDimmable.h
This uses the Adafruit_PWMServoDriver library to switch lights and dim them