### Overview

For some users, the app crashes while trying to record the screen using the **DesktopDuplication API (DirectX)** with a message like this:

> HRESULT: **[0x887A0001]**,  
Module: [SharpDX.DXGI],  
ApiCode: **[DXGI_ERROR_INVALID_CALL/InvalidCall]**   
Message: The application made a call that is invalid...

Specifically one or both of these stack traces:

> ► Title -  
>  It was not possible to release the frame.  
> ♠ StackTrace -  
   at SharpDX.Result.CheckError()  
   at SharpDX.DXGI.OutputDuplication.ReleaseFrame()  
   at ScreenToGif.Util.Capture.DirectCachedCapture.CaptureWithCursor(FrameInfo frame)  

> ► Title -  
>  It was not possible to finish capturing the frame with DirectX.  
> ♠ StackTrace -  
   at SharpDX.Direct3D11.Texture2D.GetDescription(Texture2DDescription& descRef)  
   at ScreenToGif.Util.Capture.DirectImageCapture.GetCursor(Texture2D screenTexture, OutputDuplicateFrameInformation info, FrameInfo frame)  
   at ScreenToGif.Util.Capture.DirectCachedCapture.CaptureWithCursor(FrameInfo frame)  

### Cause

It's _hard_ to know exactly what is causing the crash, because the error message is kind of generic.

It only happens when trying to record with the option to capture the mouse cursor enabled.  

### Solution

> ⚠  
> There are currently no solutions to this problem. If you manage to discover what's going on, please send me an email explaining it.  
> https://www.screentogif.com/contact.html  
> ⚠  


The only way to circumvent this issue is by disabling the cursor capture on Options > Recorder.

--------------------

As a test, you could also force the app to run on your integrated GPU, but I'm not sure if it will help in any way.
(Tell me if it works)

1. By opening the control panel of your GPU (NVIDIA Control Panel or AMD equivalent):
<p align="center"><img alt="nvidia control panel" src="https://github.com/NickeManarin/ScreenToGif-Website/blob/master/wiki/Issues-DirectX-NVidia.png"/></p>

2. By opening the Windows Settings ([available since Windows build 17093](https://blogs.windows.com/windowsexperience/2018/02/07/announcing-windows-10-insider-preview-build-17093-pc/)):  
  a. Windows Settings > System > Display > Graphics settings (bottom of the page) > Classic app > Browse > (select app name on list) > Options > (Select `Power saving` option) > Save
<p align="center"><img alt="windows settings" src="https://github.com/NickeManarin/ScreenToGif-Website/blob/master/wiki/Issues-DirectX-Settings.png"/></p>
