# Welcome #
Welcome to the JHelioviewer handbook! We hope you enjoy using JHelioviewer and very much welcome any feedback. This handbook will guide you through the usage of JHelioviewer to browse solar image data from SOHO and SDO. If there are any problems please look at the [[FAQ|Common-issues]] or [file a bug report](https://github.com/Helioviewer-Project/JHelioviewer/issues).

# Launching JHelioviewer and System Requirements #
JHelioviewer is written in Java and supports Windows, OS X and Linux (64-bit). You can download the latest version of JHelioviewer [http://www.jhelioviewer.org/download.html here]. You computer will need an OpenGL 2.1 compatible graphics card and current drivers.

### Windows ###
Double-click the .exe file  and follow the instructions on the screen.

### OS X ###
We offer a OS X application bundle as a disk image. Simply drag the JHelioviewer icon into the Applications folder:

[[Image:Mac_OS_Install.png]]

Now you can start JHelioviewer like any other application on your computer and e.g. drag the icon into the Dock.

### Linux ###
We offer prebuilt RPM and DEB packages which should run on most x86-64 Linux distros.

## Basic usage ##
### Main user interface ###
This screenshot illustrates the main user interface elements of JHelioviewer:

[[Image: JHV 2.1 screenshot_w900.jpg]]

* '''Tool bar''' - Select zoom mode (you can also use the mouse wheel or track pad to zoom when the cursor is in the main panel), toggle between panning mode (hand icon), region selection (rubber-band rectangle) and solar-rotation tracking (cross-hairs) 
* '''Overview''' - Helps to navigate large images
* '''Movie Controls''' - Play image sequences
* '''Layers''' - Layer manager to overlay image series (top of list = top of image stack) 
* '''Image Adjustments''' - Change colors, apply filters etc.
* '''HEK Events''' - Select solar event markers (will be overlaid as markers in main window)
* '''Info Bar''' - Display information about zoom, image quality levels, cursor coordinates, JPIP server status, metadata availability and rendering mode (OpenGL or Software)
* '''Main window''' - Main display panel
* '''Event Marker''' - Displays information about solar events, e.g. coronal holes, upon clicking

### Mouse and Keyboard Shortcuts in JHelioviewer ###

JHelioviewer has a number of mouse and keyboard shortcuts to speed up your browsing.  You can see a list of shortcuts on JHelioviewer at any time by pressing the F1 key.

<TABLE border="1" summary="Mouse Shortcuts"><CAPTION><EM>Mouse Shortcuts</EM></CAPTION>
<TR><TH width = 120px align = center>Shortcut</TH><TH width = 200px>Action</TH></TR>

<TR><TD align = center>Double left-click</TD><TD>Zoom in</TD></TR>
<TR><TD align = center>Double right-click</TD><TD>Zoom out</TD></TR>
<TR><TD align = center>Mouse-wheel up</TD><TD>Zoom in</TD></TR>
<TR><TD align = center>Mouse-wheel down</TD><TD>Zoom out</TD></TR>
</TABLE>


<TABLE border="1" summary="Keyboard Shortcuts"><CAPTION><EM>Keyboard Shortcuts</EM></CAPTION>
<TR><TH width = 120px align = center>Shortcut</TH><TH width = 200px>Action</TH></TR>
<TR><TD align = center>ALT + c</TD><TD>Center the image</TD></TR>
<TR><TD align = center>ALT + t       </TD><TD>Toggle fullscreen display</TD></TR>
<TR><TD align = center>ALT + ,   </TD><TD>Zoom in</TD></TR>                      
<TR><TD align = center>ALT + .  </TD><TD>Zoom out</TD></TR>                     
<TR><TD align = center>ALT + k       </TD><TD>Zoom to fit</TD></TR>
<TR><TD align = center>ALT + l       </TD><TD>Zoom to native resolution</TD></TR>
<TR><TD align = center>ALT + p       </TD><TD>Play/pause movie</TD></TR>
<TR><TD align = center>ALT + b       </TD><TD>Step to previous frame</TD></TR>
<TR><TD align = center>ALT + n       </TD><TD>Step to next frame</TD></TR>
<TR><TD align = center>F1            </TD><TD>Display help</TD></TR>
</TABLE>

<br>

### Cool things to do with JHelioviewer ###
* Browse more than 14 years worth of [SOHO data](http://sohowww.nascom.nasa.gov/) as well as the latest high-resolution images from SDO/AIA.
* Create your own movies of the Sun
* Apply filters like color tables and sharpening to movies in real-time
* Export movies in various formats
* Track features of the Sun by compensating the differential solar rotation

## Further topics ##
### Updates ###
If your computer is connected to the Internet, JHelioviewer will periodically check for updates and will inform you if a new version is available.

## Additional support ##
In addition to this user guide, we are happy to answer your questions per mail. Send your inquiries to support@jhelioviewer.org.