# Most common issues

You can double check if everything was installed correct by going to [Gamepad Tester](https://gamepad-tester.com) - when you press WASD it'll show you 1 controller input moving around. If you see more than 1 controller, please refer to [Player slot 1 error](#-player-slot-1-error-everything-is-setup-but-you-cant-move).

## 🚨 Updated to V1.3.1 and it doesn't work anymore

**Symptom:**
After the Wooting Double Movement app updated to v1.3.1 it stopped to work, but everything is setup correct.

**Problem:**
ViGEm was reinstalled with the update but something went wrong and now it doesn't emulate the virtual controller anymore.

**✅ Solution:**
Download the [latest version of ViGEm](https://github.com/ViGEm/ViGEmBus/releases/tag/setup-v1.17.333) (The controller emulator software the Wooting double movement app runs on).

## 🚨 Windows Smart Screen is blocking the app installation

**Symptom:**
When trying to install the application Windows gives a warning that the application isn't trusted (yet) and obscures the continue button as a hyperlink.

**Problem:**
Wooting Technologies B.V. windows software license was recently extended. This resets a lot of credibility built from past software releases and we need to build up credibility again with more downloads and installations. This is a standard window Windows shows to encourage software developers to pay licenses.

**✅ Solution:**
ignore it and confirm the installation.

## 🚨 Fortnite UI glitches between controller and Kbm UI

**Symptom:**
Your GUI switches between the controller and keyboard mouse interface when you move with WASD, even though you have lock mouse input interface.

**Problem:**
If you alt-tab (out of focus) fortnite, it opens the tab menu, when you go back in the game and use "toggle map" bind before closing this menu, it'll get stuck. This is a Fortnite bug.

**✅ Solution:**
Press ESC twice
or
open and close your inventory

👀 Video:
https://youtu.be/r8ZtYhhPZW0

## 🚨 When you walk, it's regular keyboard movement or worse

**Symptom:**
You have unbinded the WASD keyboard movement keys in the Fortnite settings and enabled the Wooting Double Movement, but you only get regular  keyboard or weird movement in Fortnite. When you disable the Wooting Double Movement, you can still walk around with WASD.

**Problem:**
Your Fortnite settings are glitched.

**✅ Solution:**
Select a default setting preset from the Keyboard binding preset menu under Keyboard settings.

![Fortnite keyboard binding preset](https://i.imgur.com/7t73PAU.png)

## 🚨 Only when Fortnite is out of focus, you can get double movement

**Symptom:**
When Fortnite is out of focus, you can get double movement, when it's in focus it doesn't work

**Problem:**
You're missing Microsoft dependencies with clearance for the application.

**✅ Solution:**
Please install the latest version of [Microsoft Visual C++](https://support.microsoft.com/en-us/topic/the-latest-supported-visual-c-downloads-2647da03-1eea-4433-9aff-95f26a218cc0). [Direct download link](https://aka.ms/vs/16/release/vc_redist.x64.exe) 

Alternative is to run the application as administrator - but this does not permanently fix the issue.

## 🚨 Player slot 1 error, everything is setup but you can't move

**Symptom:**
You get the error window that you need to utilize player slot 1, but it's now in another player slot.
OR
You can't move at all in Fortnite while the Wooting DM application is running in the background enabled.

**Problem:**
The virtual controller is not in player slot 1. Fortnite only takes input from controllers connected to player slot 1. When multiple (virtual) gamepads are connected to your PC, it'll assign them to different player slots. Whenever you reconnect the device, it'll assign you to a new slot.

**✅ Solution:**
Close down the Wooting DM app - Open your windows device manager and disconnect all (virtual) gamepad devices. If you have Key2Xinput, reWASD, or any other gamepad emulator running, close it down. Make sure it's also not running in the background hidden in the system tray. You can also force shut them through the task manager (`ctrl+alt+delete`).

Open the Wooting DM app - It should now slot into player 1 and you should have movement. If not, restart your PC and repeat this process.

If you're still having problem, you can uninstall the Xbox controllers from your device manager and then open the Wooting DM app.

![Show Xbox 360 Controllers](https://i.imgur.com/zts1uCZ.png?1) 
![Unistall xbox 360 controller](https://i.imgur.com/LCoB0Zo.png?2)

## 🚨 ViGEmBus failed to install - Error Code 2503

**Symptom:** You get Error Code 2503 during installation or see an error popup mentioning Nefarius Virtual Gamepad Emulation Bus wasn't installed properly.

**Problem:**
ViGEm wasn't installed properly due to permission issues in your temp folder.

**✅ Solution:**
You can first try to run the Wooting Double Movement app installer as administrator, it'll overwrite the existing installation and possible get the needed permissions. You can also directly download [the ViGEm driver](https://github.com/ViGEm/ViGEmBus/releases/tag/setup-v1.17.333) ([direct link](https://github.com/ViGEm/ViGEmBus/releases/download/setup-v1.17.333/ViGEmBusSetup_x64.msi)) and run it as administrator.

Otherwise you can find the issue and solution here:
https://github.com/ViGEm/ViGEmBus/issues/91


## 🚨 How to install on Windows 7

**NOTE:** Starting V1.2 we use the DualShock 4 (DS4) controller interface. Windows 7 might not always support the interface. In either case, we can't recommend our previous version using Xinput (Xbox Controller) as Microsoft has also remove legacy versions for the drivers and it's impossible to get unless it's from a 3rd party hosting website.

**Symptom:**
You receive an error message that the Wooting Double Movement app is only for Windows 10.

**Problem:**
Latest version of ViGEm (controller emulator) is not supported for windows 7.

**✅Solution**
Download the Wooting Double Movement app and close the windows 10 only error that pops up.

See [ViGEm windows 7](https://github.com/ViGEm/ViGEmBus/wiki/Prerequisites-for-Windows-7) instruction page and download:
* Install the Dot Net framework 4.8 [Download page](https://dotnet.microsoft.com/download/dotnet-framework/net48)
* Microsoft Security Advisory 3033929 for x64-based Systems [Direct download link](https://www.microsoft.com/en-us/download/details.aspx?id=46148)

Restart your PC, then download and install [ViGEm version v1.16.116](https://github.com/ViGEm/ViGEmBus/releases/tag/setup-v1.16.116) - [direct download link](https://github.com/ViGEm/ViGEmBus/releases/download/setup-v1.16.116/ViGEmBus_Setup_1.16.116.exe).

You can now use the Wooting Double movement on Windows 7.