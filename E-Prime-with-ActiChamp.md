* Recording PC: PC where the BrainVision Recorder is installed and the amplifier / BrainVision Recorder dongle are connected to. 
* Control PC: PC where E-Prime is installed on.

# (1) Installation
Install the Remote Control on the Recording PC.
## Remote Control:
• Install the “Remote Control for BrainVision Recorder” by starting the “RemoteControlSetup.exe”
• Start the “Remote Control for BrainVision Recorder”
• Make sure, that BrainVision Recorder dongle is connected
• Do not start BrainVision Recorder, it will be started automatically
• The contents of the folder "E-Prime Packages\EP2" must be copied to the folder "C:\Program Files\PST\E-Prime 2.0\Program\Packages" (adjust or create path if necessary).
###for E-Prime 2.0 Pro (EP2) – Version 2.0.8.74 or higher:
• Add BrainVisionRecorderPackage in E-prime: “Edit”  “Experiment”  “Package”
• The contents of the folder "E-Prime Packages\EP1" must be copied to the folder "C:\Program Files\PST\EPrime\Program\Packages" (adjust or create path if necessary).

# (2) Experiment settings
• Before you can start working with the BrainVisionRecorderPackage in E-Prime you must set up a new socket device for the network connection to the Remote Control. To do this, choose "Edit"  "Experiment"  "Devices"  "Add..."  "Socket". Click “Edit...” to modify:
for E-Prime 2.0 Pro (EP2) - Version 2.0.8.74 or higher:
Name: Recorder Server: IP address of recording PC or “localhost” if the recording PC and the control PC are the same Port: 6700 Connection Type: TCP
Byte Ordering: LittleEndian

# (3) "Compiler" switch
This must be defined in the "User" section of the program. To excess the “User” section, choose: “View”  “Script”. Enable the “User” tab. #Const NOEEG = {TRUE|FALSE} If this switch is turned on (TRUE), communication with the Recorder (recording PC) is deactivated. This switch can also be useful for programming and testing the E-Prime experiments outside the lab. The triggers sent to the parallel port remain active.

### DEBUGGING
This must be defined in the "User" section of the program. To excess the “User” section, choose: “View”  “Script”. Enable the “User” tab. 
`#Const DEBUGGING=True `
`The Debugging switch facilitates the debugging of programs and can be customized as desired. Example: `
`#If DEBUGGING Then `
`If (GetAttrib("Subject") > 40) Then `
`MsgBox "Caution: Subject_ID is too large" `
`End If `
`#End If`