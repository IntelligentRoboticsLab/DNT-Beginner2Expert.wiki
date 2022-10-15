# Setting up
Make sure all the robots are powered on and plugged into the switch. Also make sure you are plugged into the switch

1. In `DNT2017/build`: `make -j<number of cores>` to build teamcopy

2. In `DNT2017/build_v6: make -j<number of cores>` to compile the code

3. In `DNT2017/build/bin: ./teamcopy`. This opens the teamcopy-interface in a separate window.

## In teamcopy interface:
Drag the visible robots to their position and check the settings.

Standard settings:
+ volume: 30
+ team: dutch nao team
+ WiFi: SPL_A
+ location: Default
+ restart Naoqi: OFF
+ restart DNT: ON

Press build and when that is finished, press push. If the robots are done and nothing went wrong, they'll shout their own player number.

_For a faster teamcopy: connect to uva WiFi (or any other WiFi that is not SPL_A)._

## Troubleshooting
#### In case of robot not visible:

- Check dongle/network settings, should be set to _shared to other computers_.
- Check visability of robots on switch, just in case one renamed itself to Nao.
- Install robot
	1. In `utill/scripts: ./install robot <robot>.local`, after this robot will reboot
	2. Robocopy to installed robot
	3. Reboot robot
- SSH to robot to reboot robot

**If all else fails: change dongle or reboot laptop.**