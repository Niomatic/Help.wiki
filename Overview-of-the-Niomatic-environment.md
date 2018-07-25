# An overview of the Niomatic environment
## The logic Design and applet implementation process in the Back Panel
the processes and applet's Logic is designed in Back Panel. Drag & Drop on this page can be used to add blocks from the bottom menu. To connect the output data of a block to another block input, drag the corresponding pin and connect it to the destination pin.

## Important points for connecting the pins are as follows:
* An output can be connected to any number of inputs.
* Data is packed in two types, including Single and Array data. Pins with the same type of data packet can be connected to each other.
* The data are varied in typed which is mentioned in the data section. Pins with the same type of data can be connected. Of course, except for the Object type, which is a general and parent type, and can be connected to all other types than the trigger. 	
* Each trigger input is connected to only one trigger output. To stimulate a block with different trigger sources, ancillary blocks such as Multi Drive Trigger OR should be used.
* Each pin of the trigger output can be connected to any number of trigger input pins.
![Applet design by Drag & Drop on Back Panel](https://raw.githubusercontent.com/Niomatic/Help/master/help/images/niomatic-ide-android-backpanel-mqtt.png)

## Applet User Interface Design on Front Panel
The Front Panel is designed for the applet interface. Defining the Constraints provides the ability to design complex and responsive graphical interfaces. This page contains a Mother Page. You can add frames to the Mother Page. Each frame can contain one or more sections. Each applet can contain several frames. Frames are the same views that are displayed to the user. A view of the front panel is shown in the image below.
![UI design in the front panel of Niomatic](https://raw.githubusercontent.com/Niomatic/Help/master/help/images/niomatic-ide-android-frontpanel-ui.png)

> Drag & Drop on the Front Panel can add blocks directly to your applet. Only blocks that have a View, that is, a section visible to the user, will be shown after being added to the applet. The remaining blocks are visible on the back panel.
## Access the block settings section
To access the block settings section, you can do one of the following:
* Double-click on the desired block.
* Select the block from the menu below, then select Settings.
* When the bottom toolbar menu is open, select the block and go to the Attribute section.
## Applet run
Click the Play button to run the applet. The background color will change to green, which represents the applet's execution. Now you can test keys and other applet elements in run mode.

By clicking the Full-screen key at the top of each frame, the corresponding frame will be displayed in full screen. In this case, you exit the Mother Page and you will not scroll left / right or up / down. It is recommended to use this mode to test the applet.








