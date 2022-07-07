The controller need to be wired connected with Ubuntu rather than using bluetooth.   

And follow [this tutorial](https://wiki.ros.org/joy/Tutorials/ConfiguringALinuxJoystick) first, after you know what number your controller is, run `sudo jstest /dev/input/jsX` this command is a terminal, you should see the message is changing if you are moving joystick or pressed a button.  
 
Open `params.yaml` file and go to `Joy index` section, change the idx to corresponding value that shown in the terminal.  

> The default setting is using Xbox Elite 2 controller.