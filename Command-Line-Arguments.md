**This page details the some of the ways to activate OVRdrop's Command Line Arguments, and serves as documentation for them.**

___
### Table of Contents

  - [Methods for Activation](https://github.com/Hotrian/OVRdrop-Public/wiki/Command-Line-Arguments#methods-for-activation)
    - [Steam Launch Option Activation](https://github.com/Hotrian/OVRdrop-Public/wiki/Command-Line-Arguments#steam-launch-option-activation)
    - [Command Line Activation](https://github.com/Hotrian/OVRdrop-Public/wiki/Command-Line-Arguments#command-line-activation)
    - [Shortcut Activation](https://github.com/Hotrian/OVRdrop-Public/wiki/Command-Line-Arguments#shortcut-activation)
  - [Supported Arguments](https://github.com/Hotrian/OVRdrop-Public/wiki/Command-Line-Arguments#supported-arguments)

___
### Methods for Activation:

#### Steam Launch Option Activation

It is possible to activate these from directly inside Steam.

- Locate OVRdrop in your Steam Library
  - You may need to navigate to the `Installed`, `VR`, or `Software` subsections to see it. It is not a "Game", so it may not be displayed by default.
- Right-click OVRdrop in your Steam Library
- Click `Properties`
- On the `General` tab, under `Launch Options`, enter the desired arguments into the box, then click the `X` in the upper right corner to close the window and save your changes.
  - For example, enter `-target-title "Command Prompt"` into the box.

#### Command Line Activation

It is possible to activate these directly from the command line. Note that older versions of OVRdrop cannot be launched by the command line and will restart through Steam when launched this way, ignoring entered arguments.

- First, open the Command Prompt.
  - On Windows 10 you can Right Click the Start Button and then click "Command Prompt".
- Navigate to the OVRdrop.exe location
  - By default you can do this with `cd C:\Program Files (x86)\Steam\steamapps\common\OVRdrop`, unless you have moved your Steam Library location or installed OVRdrop to a different Steam Library. 
- Launch OVRdrop.exe with the desired flag
  - For example `OVRdrop.exe -target-title "Command Prompt"`
- OVRdrop will now start with the entered launch arguments one time.

#### Shortcut Activation

It is possible to activate these from a shortcut. Note that older versions of OVRdrop cannot be launched by a shortcut and will restart through Steam when launched this way, ignoring entered arguments.

- Create a shortcut to OVRdrop.exe
  - You can right-click the exe, then click `Create shortcut`
- Right-click the shortcut to OVRdrop.exe and click `Properties`
- Add the desired arguments at the end of the Target box
  - For example, `"C:\Program Files (x86)\Steam\steamapps\common\OVRdrop\OVRdrop.exe" -target-title "Command Prompt"`
___
### Supported Arguments:

  - OVRdrop is Made with Unity. Some of [Unity's Standalone Command Line Arguments](https://docs.unity3d.com/Manual/CommandLineArguments.html) are useful, such as `-show-screen-selector`.

  - `-cameraKeepAlive`
    - Version requirement unknown
    - Prevents the WebCam stream from shutting down when the Overlay is Disabled. This is useful for certain WebCam sources which error out when activated multiple times. Normally this shouldn't be needed, but can sometimes fix issues with the WebCam and the Overlay toggle. Has no effect on non-camera sources.
    - Example:
      - `-cameraKeepAlive`
  - `-hotkeys "Hotkey File Name"`
    - Requires v1.0.5q7 or newer
    - Uses a specific file for hotkeys
    - Examples:
      - `-hotkeys "Default"`
         - This uses `savedHotkeySettings.xml`, the default file
      - `-hotkeys "1"`
         - This uses `savedHotkeys_1.xml`
      - `-hotkeys "2"`
         - This uses `savedHotkeys_2.xml`
  - `-profile "Profile Name"`
    - Requires v1.0.5q7 or newer
    - Attempts to automatically load the specified profile
    - Examples:
      - `-profile "World - Forward Wall"`
      - `-profile "World - Left Wall"`
      - `-profile "Left Controller - Back Side"`


  - `-target-exe "Application.exe"`
    - Attempts to target a given application automatically on startup by its exe.
    - Has a lower priority than `-target-title`
    - Examples:
      - `-target-exe "firefox.exe"`
      - `-target-exe "taskmgr.exe"`
      - `-target-exe "vrmonitor.exe"`
  - `-target-title "Window Title Here"`
    - Attempts to target a given window automatically on startup by its name.
    - Has a higher priority than `-target-exe`
    - Examples:
      - `-target-title "Mozilla Firefox"`
      - `-target-title "Task Manager"`
      - `-target-title "SteamVR Status"`
  - `-twitchmode`
    - Attempts to target the Twitch Popout chat, and set the crop to the optimal setting (this is primarily for Twitch streamers).
    - Has a lower priority than `-youtubemode`, higher than `-target-title`
    - Example:
      - `-twitchmode`
  - `-youtubemode`
    - Attempts to target the YouTube Popout chat, and set the crop to the optimal setting (this is primarily for YouTube streamers).
    - Has a higher priority than `-twitchmode`
    - Example:
      - `-youtubemode`