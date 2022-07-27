Welcome to the linuxcnc_meca500 wiki!

```

Welcome to the linuxcnc_meca500 wiki!

Tasks

1). go through and check ini and hal files

2). look at finishing the "meca500.comp" with a  view to add correct startup and homing procedure from eStop.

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
```