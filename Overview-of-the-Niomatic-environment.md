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
![UI design in the front panel of Niomatic](https://raw.githubusercontent.com/Niomatic/Help/master/help/images/niomatic-ide-android-frontpanel-ui.png)