Calibrating with Oculus CV1 controllers

Note: huge, HUGE thanks to [noneedtoprogram](https://old.reddit.com/user/noneedtoprogram) on Reddit!

[Here](https://old.reddit.com/r/MixedVR/comments/l42zp4/announcing_oculus_touch_as_mixevr_controller/) is the original guide they wrote: I've just added more detail in the process from start to finish!

**Prerequisites:**

⦁	[The Touch for SteamVR Dirver](https://github.com/mm0zct/Oculus_Touch_Steam_Link/tree/main/ReleasePackage) 

⦁	A full CV1 touch kit (HMD, two controllers, at least two sensors)

⦁	The HMD you want to use. This will work for WMR, Lighthouse HMDs such as Index and Vive, and Quest (Quest will ONLY WORK WITH ALVR OR VIRTUAL DESKTOP)

⦁	[OpenVR Space Calibrator](https://github.com/pushrax/OpenVR-SpaceCalibrator/releases)

⦁	OpenVR Advanced Settings from [Steam](https://store.steampowered.com/app/1009850/OVR_Advanced_Settings/) (for creating a proper steamVR chaperone after setting up the mixedVR system -- required for certain games! Note you can also get this from [GitHub](https://github.com/OpenVR-Advanced-Settings/OpenVR-AdvancedSettings/releases) but Steam will get you the latest stable release and integrate better)

**Steps:**

1.	Have the HMD you want to use all set up with its native home (WMR Portal, Quest's Home, etc), controllers and all. If you're using WMR, follow step 1 & 2 from [here](https://github.com/PumkinSpice/MixedVR/wiki/ReadMe) for general setup guidelines (will eventually have guidelines for Quest as well)

2.	Once you have everything set up in its native environment and have installed SteamVR and anything extra such as WMR for steamVR, start steamVR. Make sure everything works. You will likely have to disable SteamVR home if you're on a G2.

3.	Exit SteamVR and steam (completely close out of steam!). Install openVR Space Calibrator.

4.	Close out of WMR portal.  If on a G2, Index, or Vive, disconnect the power from its link box. If on other WMR HMD, disconnect its USB.

5.	Set up your CV1 kit as if you were going to use that as your main VR. If you have two sensors, put them diagonal from each other for fairly decent 360 coverage (the more sensors you have, the better!). Go through the entire setup: install oculus home, set up the guardian, make sure your floor is correct, everything. Also keep in mind that your Oculus HMD will need the proximity sensor triggered and be moving regularly. I personally have mine strapped to an oscillating fan. Yes it looks silly. Embrace the silly.

6.	Close oculus home for now.

7.	Unzip the touch SteamVR driver and copy the whole folder to your steamVR path. The default path is "C:\Program Files (x86)\Steam\steamapps\common\SteamVR\drivers" then open a command line and run:

> C:\Program Files (x86)\Steam\steamapps\common\SteamVR\bin\win64\vrpathreg adddriver C:\Program Files (x86)\Steam\steamapps\common\SteamVR\drivers\OculusTouchLink

(change out the path to your own steam/steamVR install path)

8.	Plug the power back into the HMD (or plug USB back into the PC) and wait for WMR home to come up and start working. Turn on your G2 controllers. Make sure Oculus home is also running and when you click on the 'devices' tab it sees the headset and all the sensors. Wiggle/hit any buttons but the menu buttons on the touch controllers and make sure they also show up on the device list.

9.	Start the ovr_test.exe (or whichever file you replaced it with). Give your oculus HMD a little wiggle.

10.	Put on your G2 and start steamVR from the WMR menu

11.	On the space calibrator screen, the left side should show your WMR devices and the right side should show your oculus devices. Both sides have a drop-down menu and sometimes you have to manually pick the universe you want to use from there. Pick a WMR controller on the left and a touch controller on the right. You should pick the same ‘hand’ (there’s an ‘identify’ button that makes the controllers you’ve picked vibrate). Click ‘copy chaperone bounds’ on the bottom of the space calibrator menu. NOTE: sometimes the 'wrong' controller wants to be the input in which case you may need to contort yourself a bit to pick everything with the not yet calibrated touch controllers.

12.	With the WMR and Touch controller you’ve picked in the same hand (and make sure the tracking rings on the WMR controller can be seen by the G2) choose "Very slow calibration" (if this is your first time), and then click "Start Calibration". Now start slowly moving the hand holding both controllers around in a figure 8 pattern, back and forth and in and out. The HMD needs to be able to see the WMR controller while doing this so don’t swing wildly or like over your head or behind your back. After 30-40 seconds the touch controller should pop into place over the WMR controller and the space calibrator window should read ‘calibration complete’.

13.	At this point you’re all calibrated and it should save! You only need to and should only "calibrate" one controller (this is because you're not actually calibrating controllers, you're calibrating the WMR and SteamVR play spaces using a controller). It is likely only one of the controllers shows up when outside of the steamVR menu and/or you can't click any buttons on the touch controllers. Just exit out of steamVR, turn off your WMR controllers, and go back into SteamVR (you can open it from the desktop)

From here, set up a proper steamVR chaperone so everything runs correctly: https://github.com/PumkinSpice/MixedVR/wiki/ReadMe#using-steamvr-chaperone-instead-of-wmr-bounds