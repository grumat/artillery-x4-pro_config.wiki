Although there exists a good support video on how to do this I repeat the steps with some additional details.


# Resources

Firmware download page:
- USA: [https://artillery3d.com/pages/download](https://artillery3d.com/pages/download)
- EU: [https://eu.artillery3d.com/pages/download](https://eu.artillery3d.com/pages/download)

eMMC writer: [Balena Etcher download page](https://etcher.balena.io/).

Tutorial: [https://www.youtube.com/watch?v=m7mfMej6Y5I](https://www.youtube.com/watch?v=m7mfMej6Y5I)

Makerbase EMMC Adapter: [See website](https://makerbase3d.com/product/makerbase-emmc-adapter-v2-usb-3-0-reader-for-mks-emmc-module-micro-sd-tf-card-mks-pi-mks-skipr/?srsltid=AfmBOooutYuC-FBVqDLBYTtDG7QihIqrXcIuuHLEnqaJgMK0-GYNu_sN)

Printer eMMC module: You have to open the base cover of the printer. The module is tight with two screws.


## Selecting eMMC Image

For the eMMC preparation you should select the Image File, either **X4 Pro** or **X4 Plus**, according to your printer model.

In the case of my printer, the X4 Pro the file to download is the `X4 Pro Image Flashing Tool V1_5_3.img` file. Please ignore the virus verification notice of google drive, when downloading it.

If you have the X4 Plus printer, the file is called `yuntu_x4Plus_V1_5_0_2024_0628.img`.

It is important not to mix these files. Although controller board and cabling is the same, bed sizes are very different and hard-coded into each image file.

> **Note:** Image sizes are big. You should have a good connection for this operation.


## Writer Tool (Balena Etcher)

Please download the latest version and install it in your computer.


## Makerbase EMMC Adapter

This is the adapter:

![Reader/Writer](https://makerbase3d.com/wp-content/uploads/2024/08/EMMC-ADAPTER-2-510x510.png)

It can be easily found on AliExpress, eBay or Amazon.


## eMMC module

> **Important!** Make sure your printer is powered off and disconnected from the mains.

The eMMC is attached to the main board of the printer with two screws. Yo have to remove the module and connect to the **Makerbase EMMC Adapter**.

The image shown the module connected to the readers socket:

![eMMC Module](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQaajOAt_zSU70_3PoEk2YjO8dU9iOoGgwzTA&s)

> In my case I opted to buy a 32GB module with the reader on AliExpress, so my printer has more space. These modules are very common and also found on Elegoo and QIDI printers.


# Writing Image

Connect the eMMC module to the socket on the reader and insert it into a free USB port.

Open Balena Etcher and press **[Flash from File]** button:

![balena-flash-file-fs8.png](images/balena-flash-file-fs8.png)

Then select the image file (`X4 Pro Image Flashing Tool V1_5_3.img` or `yuntu_x4Plus_V1_5_0_2024_0628.img`).

The next step is to click the **[Select target]** button:

![balena-select-target-fs8.png](images/balena-select-target-fs8.png)

Then select the writer unit according to your configuration:

![balena-select-target-drive-fs8.png](images/balena-select-target-drive-fs8.png)

Then click the **[Select]** button.

To start the write operation click on the **[Flash!]** button.

> You need an administrative account to use this tool and depending on your configuration an administrative prompt may happen.

The write operation may take some time:

![balena-writing-fs8.png](images/balena-writing-fs8.png)


# Reinstalling eMMC into printer

After Balena etcher has finished my windows Machine complained about the disk needing a fix. You can ignore this and just wait until the tool prompts you it has finished.

Balena Etcher *safely eject* the writer from your computer.

So to finish do the following steps:
- Unplug the reader from your PC
- Unplug the eMMC from the reader
- Gently insert it back into the printers main board
- Gently fix the screws back. You don't need to excessively tighten the screws.
- Close everything.
- Connect printer to main power supply and turn it on

It is expected a full start of the printer, like in a brand new device.
Because the image is in a cleared state, **all calibrations** are required to be performed before you can print.

