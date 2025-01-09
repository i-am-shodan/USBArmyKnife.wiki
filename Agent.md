# How does the agent work?

The agent is a C# based binary which communicates with the USB Army Knife over serial. It also:
* hosts a VNC server which screen data over serial to the USB Army Knife which in turn transfer it over a web socket to NoVNC.
* provides a method to execute commands on the victim machine and return stdout as logs in the USB Army Knife.
* report status information, such as computer name, from the victim machine.

The agent is currently install by a script in the samples directory. This script:
* Attempts to execute in.bat on every connected drive
* in.bat copies all the agent binaries to %APPDATA%
* in.bat then creates a scheduled task which loads the PortableApp.dll into a dllhost.exe executable.
  * The schedule task contains argument for VID and PID so that the agent knows which USB device to talk to
  * If you change the VID and PID after installing the agent then you'll need to change these arguments.

# How can it be removed?

1. Stop and then delete the scheduled task created by the agent, currently called 'Security Script'.
1. Kill any dllhost.exe processes, any of these could host a running agent.
1. Delete the agent binaries from %APPDATA%, these will likely be the only files ending in DLL.

If you are using the example agent script to install you'll also need to remove the 'agentInstalled' file on your SD card.