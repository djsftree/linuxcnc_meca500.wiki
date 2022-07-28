From: Rod Webster <[rodw@vehiclemods.net.au](mailto:rodw@vehiclemods.net.au)>
Date: Thu, 28 Jul 2022 at 21:20
Subject: Re: [Emc-developers] Addition Ethercat Homing Routine/Variable
To: EMC developers <[emc-developers@lists.sourceforge.net](mailto:emc-developers@lists.sourceforge.net)>

Nicklas,
this will be a pretty big brain dump so please read on.

This is where Dewey's work comes in to solve your problem. You can now write a custom homing component and install it using halcompile.
You need to start by reading the homecomp docs  http://linuxcnc.org/docs/devel/html/man/man9/homecomp.9.html
Then refer to the sample code https://github.com/LinuxCNC/linuxcnc/blob/master/src/hal/components/homecomp.comp
You also become familiar with homing.c  https://github.com/LinuxCNC/linuxcnc/blob/master/src/emc/motion/homing.c
Homing starts in homing_init() https://github.com/LinuxCNC/linuxcnc/blob/master/src/emc/motion/homing.c#L1411
You might also like to review Dominic Braun's cia402 component https://github.com/dbraun1981/hal-cia402 for CANOpen/CIA402 related stuff.

homing_init() in homing.c has been reworked so the default code is moved to base_homing_init()
This allows a custom version of homecomp to totally rewrite the homing code in homing_init and other procedures who have base versions in homing.c
So a custom homing module for CANopen devices might live in a file called canopen_home.comp and contain its own version of homing_init() that starts the homing process and just waits until the drive signals homing is completed, then set the joint.N.homed pin to true.

Dominc has some useful stuff in his component and triggered homing using joint.N.index-enable
But Daniel and I found this was not enough, changes to homing.c was required. 

Then Dewey released his custom homing module we are discussing here. Dominic's code has two functions read_all() and write_all() to transfer data to and from ethercat slaves. I think this could be quite a useful technique.

I think this could be replicated in canopen_home.comp by extending 

void read_homing_in_pins()
write_homing_out_pins() 

and creating any additional CANopen pins at the joint level.

I did attempt this and got close as I could init the homing process but cancelling it did not restore the correct state and I did not proceed due to time constraints. I will say working in a homecomp becomes quite complex because you have to deal with all joints at once so additional data (and pins) must be stored in

static custom_home_local_data customH[EMCMOT_MAX_JOINTS]; 

ref: https://github.com/LinuxCNC/linuxcnc/blob/master/src/hal/components/homecomp.comp#L96

By comparison the cia402.comp only needs to deal with one joint per instance.

My work on this is here https://github.com/rodw-au/ciahome but after I started, Dewey made a lot of changes to simplify writing a custom homing module. 

In the version I was working with every procedure in homing.c needed to be included in the comp by using the base procedures in homing.c. This is no longer required. You only need to redefine the procedures you want to redefine. So my work needs to be rewritten to follow the current code base.

I hope this helps. It would be awesome if a more experienced developer could have a go at this. Daniel and I will be cheering from the side lines.
