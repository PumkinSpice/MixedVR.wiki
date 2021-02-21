Calibrating with Oculus CV1 controllers

Note: huge, HUGE thanks to [noneedtoprogram](https://old.reddit.com/user/noneedtoprogram) on Reddit!

[Here](https://old.reddit.com/r/MixedVR/comments/l42zp4/announcing_oculus_touch_as_mixevr_controller/) is the original guide they wrote: I've just added more detail in the process from start to finish!

Prerequisites:

**Required:**

⦁	The Touch steamVR Driver: https://drive.google.com/file/d/1IQN9OT5uEIVO9GjIQn7RH2FthrSPl2qF/view

⦁	A full CV1 touch kit (HMD, two controllers, at least two sensors)

⦁	OpenVR Space Calibrator

**Optional**

⦁	Other files to use with the SteamVR Driver:

https://drive.google.com/file/d/1OAGD8qdRdRHoQamzFshMyeIhYAsOF9TX/view
 -- improved haptics (run this exe instead of the one from Touch SteamVR Driver)

https://drive.google.com/file/d/1wb8A7Vm71WNRclRms2Q-rzVIXfapU248/view
-- max haptics (run this exe instead of the one from Touch SteamVR Driver)

https://drive.google.com/file/d/1-ba9dATRl6BcrKL88aayfn7G07VT9FPw/view 
-- basic skeletal input (replace the dll of the same name in the Oculus SteamVR Driver folder)

https://drive.google.com/file/d/1WSmpc-jI-jIa7prmv2qUmeiEf50Mwo_m/view 
-- run these two files instead of the original exe file if you have a multi-monitor setup

⦁	OpenVR Advanced Settings (for creating a proper steamVR chaperone after setting up the mixedVR system -- required for certain games!)

**Steps:**

1.	Have your WMR all set up with the WMR portal, controllers and all. Set up for 'all experiences'. Install SteamVR as well as Windows Mixed Reality for SteamVR from Steam (do not either yet though!). Make sure the tracking is solid. If your WMR tracking isn’t good, you’ll have drift when combined with lighthouse tracking. Some general tips: your room lighting should be good, but from ‘non natural’ sources. Sunlight shouldn’t be coming in from windows and make sure there’s nothing reflective in the room (these two can mess up both WMR and lighthouse tracking). Make sure your walls/floor aren’t all one plain color and are different enough from each other. When you first set up for room scale and it asks you to center, try and get a good 'anchor point' in your room. Something that is big and high contrast and won't move.

2.	Once you have everything set up in WMR portal and have installed SteamVR and WMR for SteamVR, start steamVR. Make sure everything works. You will likely have to disable SteamVR home if you're on a G2.

3.	Exit SteamVR and steam (completely close out of steam!). Install openVR Space Calibrator.

4.	Close out of WMR portal.  If on a G2, disconnect the power from its link box. If on other WMR HMD, disconnect its USB.

5.	Set up your CV1 kit as if you were going to use that as your main VR. If you have two sensors, put them diagonal from each other for fairly decent 360 coverage (the more sensors you have, the better!). Go through the entire setup: install oculus home, set up the guardian, make sure your floor is correct, everything. Also keep in mind that your Oculus HMD will need the proximity sensor triggered and be moving regularly. I personally have mine strapped to an oscillating fan. Yes it looks silly. Embrace the silly.

6.	Close oculus home for now.

7.	Unzip the touch SteamVR driver and copy the whole folder to your steamVR path. The default path is "C:\Program Files (x86)\Steam\steamapps\common\SteamVR\drivers" then open a command line and run:

> C:\Program Files (x86)\Steam\steamapps\common\SteamVR\bin\win64\vrpathreg adddriver C:\Program Files (x86)\Steam\steamapps\common\SteamVR\drivers\OculusTouchLink

(change out the path to your own steam/steamVR install path)

8.	Replace whichever files you want to from the optional files in this folder, or put the exe of the option you want to run in the folder as well.

9.	Plug the power back into the G2 linkbox (or plug USB back into the PC) and wait for WMR home to come up and start working. Turn on your G2 controllers. Make sure Oculus home is also running and when you click on the 'devices' tab it sees the headset and all the sensors. Wiggle/hit any buttons but the menu buttons on the touch controllers and make sure they also show up on the device list.

10.	Start the ovr_test.exe (or whichever file you replaced it with). Give your oculus HMD a little wiggle.

11.	Put on your G2 and start steamVR from the WMR menu

12.	On the space calibrator screen, the left side should show your WMR devices and the right side should show your oculus devices. Both sides have a drop-down menu and sometimes you have to manually pick the universe you want to use from there. Pick a WMR controller on the left and a touch controller on the right. You should pick the same ‘hand’ (there’s an ‘identify’ button that makes the controllers you’ve picked vibrate). Click ‘copy chaperone bounds’ on the bottom of the space calibrator menu. NOTE: sometimes the 'wrong' controller wants to be the input in which case you may need to contort yourself a bit to pick everything with the not yet calibrated touch controllers.

13.	With the WMR and Touch controller you’ve picked in the same hand (and make sure the tracking rings on the WMR controller can be seen by the G2) choose "Very slow calibration" (if this is your first time), and then click "Start Calibration". Now start slowly moving the hand holding both controllers around in a figure 8 pattern, back and forth and in and out. The HMD needs to be able to see the WMR controller while doing this so don’t swing wildly or like over your head or behind your back. After 30-40 seconds the touch controller should pop into place over the WMR controller and the space calibrator window should read ‘calibration complete’.

14.	At this point you’re all calibrated and it should save! You only need to and should only "calibrate" one controller (this is because you're not actually calibrating controllers, you're calibrating the WMR and SteamVR play spaces using a controller). It is likely only one of the controllers shows up when outside of the steamVR menu and/or you can't click any buttons on the touch controllers. Just exit out of steamVR, turn off your WMR controllers, and go back into SteamVR (you can open it from the desktop)

From here, set up a proper steamVR chaperone so everything runs correctly: https://github.com/PumkinSpice/MixedVR/wiki/ReadMe#using-steamvr-chaperone-instead-of-wmr-bounds