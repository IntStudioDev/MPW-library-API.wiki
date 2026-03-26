# Outdated; needs to be rewritten

# Description
The MPW library allows you to create several types of windows.  
**Window types:**
* Window - the simplest window with a close button.
* Normal window - a window with a minimize button.
* Warning window - a small window with text.
  * Warning window with 2 buttons - Warning window with OK and Cancel buttons.
  * Warning window with a group of buttons - a warning window with a group of buttons that can be customized.

Since there is no mod dependency system yet, MPWAPI uses _System.Reflection_ and window shells to work with them conveniently.  

# How to use?
To create a window you need to use methods from MPWAPI, for example:
```cs
(NormalWindowShell window, RectTransform viewport) = MPWAPI.CreateNormalWindow("Window name");
```
* window - the shell of the created window, use it to interact with the window.  
* viewport - the frame where you should add content, it will clip everything that goes beyond its borders.
