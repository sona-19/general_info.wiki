Commands and Modes

To start SITL Copter

         cd ~/ardupilot/ArduCopter
         sim_vehicle.py --map --console


<b>Guided Mode</b>

This section explains how to take off in GUIDED mode. The main steps are to change to GUIDED mode, arm the throttle, and then call the takeoff command. Takeoff must start within 15 seconds of arming, or the motors will disarm!
At time of writing, Copter only supports takeoff in guided mode; if you want to fly a mission you first have to take off and then switch to AUTO mode. From AC3.3 it will be possible to take off in AUTO mode too.

         mode guided
         arm throttle
         takeoff 40

Copter should take off to an altitude of 40 metres and then hover (while it waits for the next command).

The most common sources of difficulty taking off are:
<ul>
    <li>Starting in any mode other than GUIDED.
    <li>Attempting to takeoff when the vehicle is not armed. This can happen if you call takeoff too slowly after arm throttle, or if the vehicle fails pre-arm checks.
</ul>



<b>Changing flight mode - circle and land</b>

The command below shows how to put Copter into CIRCLE mode with a CIRCLE_RADIUS of 2000cm. This will fly the Copter in a circle at a constant altitude, with the front pointed towards the centre of the circle.

         mode circle
         param set circle_radius 2000


If you set the CIRCLE_RADIUS to zero the vehicle will rotate in place.

Copter supports a number of other flight modes, which you can list in MAVProxy using the mode command:

LAND> mode
LAND> ('Available modes: ', ['RTL', 'POSHOLD', 'LAND', 'OF_LOITER', 'STABILIZE', 'AUTO', 'GUIDED', 'DRIFT', 'FLIP', 'AUTOTUNE', 'ALT_HOLD', 'LOITER', 'POSITION', 'CIRCLE', 'SPORT', 'ACRO'])


You can change the mode by specifying mode modename. Many of the modes can be set by just entering the mode name, e.g. rtl, auto, stabilize etc.

For example, to land right where you are you would use the command: mode land. To return to the launch point and then land you would use the command: rtl.


<b>Guiding the vehicle</b>

Once you’ve taken off you can move the vehicle around the map in GUIDED mode. The easiest way to do this is to right-click on the map where you want to go, select Fly to, and then enter the target altitude.

           guided ALTITUDE
           guided LAT LON ALTITUDE


In addition to takeoff, you can send the following commands in GUIDED mode:

             setyaw ANGLE ANGULAR_SPEED MODE  (MODE is 0 for "absolute" or 1 for "relative")
             setspeed SPEED_VALUE
             velocity x y z   (m/s)


<b>Flying a mission</b>

You can load a mission at any time using the wp load command. After you’ve taken off the current mission will start as soon as you change to AUTO mode.

The example below shows how to load and start one of the test missions, skip to the second waypoint, and loop the mission:

              wp load ..\Tools\autotest\CMAC-circuit.txt
              mode auto
              wp set 2
              wp loop




<b>Testing the vehicle</b>

MAVProxy allows you to list all the parameters affecting the vehicle and simulation using param show *, and to set any parameter using: param set PARAM_NAME VALUE. 
