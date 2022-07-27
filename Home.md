Welcome to the linuxcnc_meca500 wiki!

```

Welcome to the linuxcnc_meca500 wiki!

Tasks
1). go through and check ini and hal files
2). look at finishing the "meca500.comp" with a  view to add correct startup and homing procedure from eStop.
3). review kinematics, pyvcp.xml, vismach and connect the models up correctly to gui and joints etc.

safty chain (estop btn, power_on btn implemented in hardware)

**estop case :** 
ctrl.deactivate = 1
ctrl.home = 0
ctrl.homed = 0
motion.set-point = 0

**safty chain on (estop disabled) :**
ctrl.deactivate = 0
ctrl.activate = 1
when status.activated
    ctrl.home = 1
when status.homed
    emc-enable-in true (the power on btn in gui will gets accesable)
    vel-command 21
    motion.set-point 1
    motion.move-id 0



{normal .comp headers, as you have}
pin out signed state;
pin out float timer;
...
FUNCTION(_){
...
switch (state){
case 0: // waiting
  if (! enable) return;
  output_1 = 1;
  timer = 1000;
  state = 1;
  break;
case 1:
  timer -= fperiod;
  if (timer > 0) return;
  output_2 = 1;
  timer =  1500;
  state = 2;
  break;
case 2:
  timer -= fperiod;
  if (timer > 0) return;
 output_3 = 1;
  timer = 500;
  state = 3;
. break;
case 3:
...


```