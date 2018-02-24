# **Get DS4Windows Up And Running Quickly**

1.  Download and install the Windows Driver Kit from the Microsoft website.
    Microsoft WDK: https://docs.microsoft.com/en-us/windows-hardware/drivers/download-the-wdk

On the Microsoft WDK site, skip over step 1, then download and install the WDK in step 2.  This will install a crucial program called devcon.exe

2. Download the following file, and copy the contents to a folder of your choice:
    [HidGuardian Helper Files.zip](https://github.com/Ryochan7/DS4Windows/files/1753664/HidGuardian.Helper.Files.zip)

3.  Open the folder you created in step 2, then right-click on 'Install HIDGuardian' and select 'Run as administrator'.  This will install the HIDGuardian filter driver.

4.  Install DS4Windows.  Minimum recommended version: v1.4.111. Recommended: latest
    DS4Windows Releases: https://github.com/Ryochan7/DS4Windows/releases

5.  You can either update the registry with the list of devices to guard manually, through a pre-compiled .reg file, or via DS4Windows.  See next steps 5a to 5c - pick one only.

    5a. Manual method - If you want to do it this way, you can get the necessary info out of the file mentioned in step 4b.  If you need help using regedit, you probably shouldn't be using regedit ;)  As I see it, there's no need to do it the hard way when others have made it easy for you :)  

    5b. Registry file import - double-click on the .reg file 'HID Guardian AffectedDevices' and merge this into your Windows registry.

    5c. If DS4Windows is running, terminate it.  Then run DS4Windows as administrator by opening the folder where DS4Windows is saved, right-click on DS4Windows and select 'Run as administrator'.  Then under the Settings tab, select 'Write HID Guardian Device List'.   Note, if DS4Windows is not running as administrator, it will not be able to write to the Windows registry.

You should be good to go.

Quick-Start Guide Author: Tristan Young
Last updated: February 23 2018
