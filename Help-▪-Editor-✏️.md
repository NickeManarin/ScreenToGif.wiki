<p align="center"><img alt="editor" src="https://github.com/NickeManarin/ScreenToGif-Website/blob/master/screenshots/Editor.png"/></p>

The **Editor** is the main feature of ScreenToGif. It allows you to fine tune your recording (by removing unwanted frames, by adding annotations, _etc._) and also allows you to import gif and videos. 

It can be divided into four parts: 
* **The ribbon:** It's a top bar that holds the options to edit and save your project.
* **The viewer:** It's an image viewer that shows the current selected frame. This controls adjusts itself to the DPI of your content.
* **The action sidebar:** It's a panel that opens to the right side of the window. It's used to display the options of each feature of the **Editor**, such as **_Captions_**, **_Free Drawing_**, **_Save As_**, _etc_.
* **The frame list (and bottom controls):** Displays the list of frames of the project. It also has a shortcut for the playback controls.

### [[Ribbon|Help ▪ Editor ✏️ ▪ Ribbon]]
[[See this page|Help ▪ Editor ✏️ ▪ Ribbon]], to learn more about it.

### Viewer

<p align="center"><img alt="viewer" src="https://github.com/NickeManarin/ScreenToGif-Website/blob/master/screenshots/Viewer.gif"/></p>

The viewer consists of a zoomable control that supports *Mouse + Keyboard* interactions:  
* **Zoom** <kbd>Ctrl + Scroll</kbd>: From 5% to 500%, using the scrollwheel while hovering the viewer to zoom.  
* **Seek** <kbd>Scroll</kbd>: Use the scrollwheel while hovering the viewer to seek (navigate among frames).  

### [[Action sidebar|Help ▪ Editor ✏️ ▪ Action sidebar]]
[[See this page|Help ▪ Editor ✏️ ▪ Action sidebar]], to learn more about it.

### Frame list (and bottom controls)

<p align="center"><img alt="frame list" src="https://github.com/NickeManarin/ScreenToGif-Website/blob/master/wiki/Editor-FrameList.png"/></p>

At the bottom of the **Editor** window, the app has this set of elements:

#### **Frame list** (top): 

Uh, it displays the frames. If you right-click on top of it, a context menu will open:

<p align="center"><img alt="frame list" src="https://github.com/NickeManarin/ScreenToGif-Website/blob/master/wiki/Editor-FrameList-ContextMenu.png"/></p>

* **Open image**: It opens the first selected frame with your default image viewer.  
* **Open folder**: It browses to the folder where the app stores the frames. Take care to not change anything on that folder, because it will break the project (you may lose data).  
* **Export image**: It opens the **Save As** panel, with the file type **Image (frames)** selected.  

#### **Progress bar** (bottom left, currently hidden): 
It shows the progress of some task that usually takes more time to finish, such as loading frames, applying some overlay, _etc_.

#### **Quick hints** (bottom, currently hidden): 
Displays a hint about the current open panel, such as if the feature will be applied to all frames or not.

#### **Zoom** (bottom):
It allows you to change the zoom of the viewer. The zoom can be controlled by some element on the **Ribbon** too.

#### **Frame counters** (bottom):
It's a small element that displays the _**total count of frames**_, the _**selection count**_ and the **_first selected frame index_**.

#### **Playback controls** (bottom right):
It allows you to play/pause the playback and skip frames. The same controls can be found in the **Ribbon**.