To setup the servo tilt camera stabilization on Naze32 / AfroMini:

Hardware:
1. Connect your tilt servo to 1st output, labeled as THR. Shift the rest of the ESC connections by 2. So, motor #1 connects to S1 output (3rd output pin), #2 to S2, etc. If you are adding a roll servo, connect it to the M2 (2nd output pin).

Software:
1. Enter the CLI tab in Basefligh Configurator.
1. Enter "**mixer quadp**" to set the mixer to Quad Plus
1. Enter "**feature SERVO_TILT**" to turn camera stabilization on.
1. Enter "**set gimbal_flags=1**" to set the gimbal mode to auto. Check the CLI variables page for more options.
1. Enter "**Save**" to save all the settings and reboot.
1. In the Auxiliary Configuration tab setup a switch for the **CAMSTAB** mode.
1. In the Servos tab you can change the rate of the servo and also assign a pod on your remote to the servo. That way you can adjust the camera tilt manually and automatically.