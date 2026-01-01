This article shows you how to add an additional USB connection to your printer.

# Introduction

Your printer main-board contains an unpopulated USB connector and with the addition of a cheap USB cable you can expand your printer. This is a good idea if you have a Web Cam permanently connected to your printer.

> If you intend to connect a Web Cam using this connection remember to reduce the FPS of your video capture, since the default of 15 fps may be too much for this USB connection.


# Buying a Cable

I found a USB cable in Aliexpress that has the JST 2.5 connector and 1,5m length. Most of the sellers have a 30cm cable, which is too short to be used for that purpose.

This is the link: [USB Female Terminal Data Line PH2.0 4P, 1500mm](https://www.aliexpress.com/item/1005008432970087.html?spm=a2g0o.order_list.order_list_main.17.246d18028bQpQr).


# Pin-Out

Unfortunately the pin-out used by Artillery does not match the standard cables sold by the eCommerces. This is the pin-out used by standard cables:

![usb2-connector-factory-pinout.jpg](images/usb2-connector-factory-pinout.jpg)

The pins are:
1. Red: **5V**
2. White: **D&ndash;**
3. Green: **D+**
4. Black: **GND**

# Artillery Pin-Out

The PCB has a marking on each pin that helps us to reassign the pin-out:

![usb2-pcb-pinout.jpg](images/usb2-pcb-pinout.jpg)

The correct connection pins are:
1. Red: **5V**
2. Black: **GND**
3. Green: **D+**
4. White: **D&ndash;**

# Modifying the USB Cable

First we have to remove all wires, except for the red one, which is already at the correct position.

To remove a wire from a JST terminal, you need to release the locking mechanism holding the wire in place. This is typically done by inserting a thin, flat tool (like a paperclip, small screwdriver, or specialized de-pinning tool) into the connector housing near the wire, then lifting the locking tab to release the wire. Once the tab is released, the wire and its terminal can be gently pulled out. 

## Here's a more detailed breakdown: 

1. **Identify the locking mechanism:**  
JST terminals have a small locking tab or barb that secures the wire within the connector housing. This tab is often visible from the back of the connector.
2. **Insert the tool:**  
Carefully insert the thin tool into the connector housing near the wire, aiming for the locking tab.
3. **Release the tab:**  
Lift the tab to disengage it from the wire terminal. 
4. **Remove the wire:**  
Once the tab is released, gently pull the wire and its terminal out of the connector housing. 

This is a picture showing the principles of swapping wires:

<img src="https://lowpowerlab.com/forum/index.php?action=dlattach;topic=3853.0;attach=3043;image" style="width:100%; height:auto;">

## Important considerations:

**Be gentle:**  
Avoid excessive force, as this can damage the connector or the wire. 

**Use the right tool:**  
A small flat-head screwdriver, a paperclip, or a specialized de-pinning tool can be effective. 

**Orientation is key:**  
Pay attention to the orientation of the connector and the locking mechanism to ensure you are lifting the correct part. 

## Result

This is the new pin-out (seen from the locking tabs side):

<img src="images/usb2-new-pinout.jpg" style="width:100%; height:auto;">

Finally, make sure your printer has no connection to the mains. Then open it. At the back of your printer case, you have a small cutout, where you can insert your cable. Use the existing cable paths to conduct your USB cable until you reach the main-board.

This is the location for the USB cable terminal:

![usb2-internal-connection.jpg](images/usb2-internal-connection.jpg)

> Important note: I took this picture just show where it fits. The pin-out is still unmodified in this particular picture. Do
