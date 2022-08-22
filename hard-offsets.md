```
loadrt offset count=1


addf offset.0.update-output   servo-thread
addf offset.0.update-feedback servo-thread
setp offset.0.offset -90

net a1-pos-cmd      joint.0.motor-pos-cmd  => joint.0.motor-pos-fb
net a2-pos-cmd      joint.1.motor-pos-cmd  => offset.0.in
net a2-pos-off      offset.0.fb-out  =>  joint.1.motor-pos-fb
```