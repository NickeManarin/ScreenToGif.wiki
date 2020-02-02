### Overview

For some users, the app crashes while trying to record the screen using the **DesktopDuplication API (DirectX)** with messages like these:

> HRESULT: **[0x887A0001]**,  
Module: [SharpDX.DXGI],  
ApiCode: **[DXGI_ERROR_INVALID_CALL/InvalidCall]**   
Message: The application made a call that is invalid...

<p align="center"><img alt="message" src="https://github.com/NickeManarin/ScreenToGif-Website/blob/master/wiki/Issues-DirectX-Message.png"/></p>

### Cause

It's _hard_ to know exactly what is causing the crash, because the error message is kind of generic.

If you are running the app on a notebook with a **discrete/dedicated** graphics card (like _nVidia's Geforce_ or _AMD's Radeon_), the possible cause of this crash is caused by an incompatibility with the **DesktopDuplication API (DirectX)**.

### Solution

The only way to circumvent this issue is by forcing the app to run on the integrated GPU. And it can be done via two ways:

1. By opening the control panel of your GPU (NVIDIA Control Panel or AMD equivalent):
<p align="center"><img alt="nvidia control panel" src="https://github.com/NickeManarin/ScreenToGif-Website/blob/master/wiki/Issues-DirectX-NVidia.png"/></p>

2. By opening the Windows Settings ([available since Windows build 17093](https://blogs.windows.com/windowsexperience/2018/02/07/announcing-windows-10-insider-preview-build-17093-pc/)):  
  a. Windows Settings > System > Display > Graphics settings (bottom of the page) > Classic app > Browse > (select app name on list) > Options > (Select `Power saving` option) > Save
<p align="center"><img alt="windows settings" src="https://github.com/NickeManarin/ScreenToGif-Website/blob/master/wiki/Issues-DirectX-Settings.png"/></p>

> ⚠ Even if the app is **already** running using the integrated graphics processor, the capture may fail if you are trying to record something on a secondary screen. 

Again, this is caused by an incompatibility with the API, but it cannot be circumvented, because of how the machine routes the video to the external display. 
