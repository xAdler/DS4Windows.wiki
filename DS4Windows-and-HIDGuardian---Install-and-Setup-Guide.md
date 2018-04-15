## **How To Install DS4Windows And HIDGuardian**
The scope of this document covers installation and setup of the core packages and scripts.  It does not cover configuration of DS4Windows (profiles, mappings, and options).

This installation uses the following software packages:<br>
* DS4Windows
* HIDGuardian
* Windows Driver Kit
* HIDGuardian Helper Files



## Installing DS4Windows ##
1.  Download the latest DS4Windows package.  The latest can be found here:<br/>
    https://github.com/Ryochan7/DS4Windows/releases<br/>

    Minimum required version for HIDGuardian support: v1.4.111<br/>
    Recommended version: latest<br/>

2.  Open the DS4Windows package.

3.  Open an File Explorer window (press WIN + E) and navigate to one of the following folders:<br/>
    For x86 32bit Windows:  C:\Program Files (x86)<br/>
    For x64 64bit Windows:  C:\Program Files<br/>

    Simply copy and paste one of the above locations to the address bar in File Explorer.

4.  Copy the DS4Windows folder from the window created from step 2 to the window created in step 3.

5.  If you're planning on using HIDGuardian to guarantee exclusive access to the game controller, proceed with the next steps.  Otherwise, proceed to the steps under 'Setting up DS4Windows'.


## Installing HIDGuardian ##
1.  Download the HIDGuardian package:<br/>
    https://downloads.vigem.org/stable/1.14.0.0/windows/x86_64/HidGuardian_signed_Win7-10_x86_x64_v1.14.0.0.zip<br/>

2.  Open the HIDGuardian package, and navigate to either the x86 or x64 folder.

2.  Open another File Explorer window (press WIN + E) and navigate to one of the following folders:<br/>
    For x86 32bit Windows:  C:\Program Files (x86)<br/>
    For x64 64bit Windows:  C:\Program Files<br/>

3.  Create a new folder called HIDGuardian, and copy the contents of the x86 or x64 folders in the HIDGuardian package into this folder.



## Installing the Windows Driver Kit ##

1.  Download the Windows Driver Kit from the Microsoft website.<br/>
    https://docs.microsoft.com/en-us/windows-hardware/drivers/download-the-wdk

    On the Microsoft WDK site, skip over step 1, then download and install the WDK in step 2.  This will install a crucial program called devcon.exe

2.  Install the Windows Driver Kit.


## Installing and using the HIDGuardian Helper Files ##
1. Download the following file:<br/>
    [HIDGuardian Helper Files.zip](https://github.com/Ryochan7/DS4Windows/files/1913356/HidGuardian.Helper.Files.zip)

2.  Open a File Explorer window (Press WIN + E) and navigate to the HIDGuardian installation folder.<br/>
    For x86 32bit Windows:  C:\Program Files (x86)\HIDGuardian<br/>
    For x64 64bit Windows:  C:\Program Files\HIDGuardian<br/>

3.  Open the HIDGUardian Helper Files package, and copy the contents into the HIDGUardian installation folder.

4.  In the HIDGuardian installation folder, right-click on 'Install HIDGuardian' and select 'Run as administrator'.  This will install the HIDGuardian filter driver.

5.  If you ever need to uninstall the HIDGuardian filter driver, I've included an uninstaller batch file, which also needs 'Run as administrator'.


## Update Windows Registry with list of Affected Devices ##
1.  You can either update the registry with the list of devices to guard manually, through a pre-compiled .reg file, or via DS4Windows.  See next steps 1a to 1c - pick one only.

    1a. Manual method - If you want to do it this way, you can use notepad to get the necessary info out of the file mentioned in step 1b.  If you need help using regedit, you probably shouldn't be using regedit ;)

    1b. Registry file import - double-click on the .reg file 'HID Guardian AffectedDevices' and merge this into your Windows registry.

    1c. If DS4Windows is running, terminate it.  Then run DS4Windows as administrator by opening the folder where DS4Windows is saved, right-click on DS4Windows and select 'Run as administrator'.  Then under the Settings tab, select 'Write HID Guardian Device List'.   Note, if DS4Windows is not running as administrator, it will not be able to write to the Windows registry.


## Setting up DS4Windows ##
1. Open DS4Windows.

2. Under the Settings tab, click 'Controller/Driver Setup'.

3. Follow the instructions in the newly-opened windo, performing step 1 (required), and step 2 (if running Windows 7 or below), and then perform the bluetooth pairing if using the DualShock 4 controller wirelessly.


## Major Windows Updates - HIDGuardian Stops Working ##
Performing a major Windows update clears the HIDGuardian filter driver.  To fix, re-run the Install HIDGuardian batchfile from step 4 of the 'Installing and using the HIDGuardian Helper Files' section. This includes updating from Windows 2017 Fall Creator's Update to Windows 2018 Spring Creator's Update (and any future updates), or if you subscribe to the Windows Insider Preview and receive preview updates.

Quick-Start Guide Author: Tristan Young
Last updated: April 15 2018
