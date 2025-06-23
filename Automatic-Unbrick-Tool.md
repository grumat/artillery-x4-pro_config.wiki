This article describes the use of the automatic *unbrick* tool developed by me.

# Download Link

The tool can be found on my Sourceforge repository in the following area: 
- [https://sourceforge.net/projects/artillery-sw-x4-klipper-images/files/Unbrick/](https://sourceforge.net/projects/artillery-sw-x4-klipper-images/files/Unbrick/)

> Note that the Python source code is available on the repository.

## Advice

I developed the tool as a last resort when your printer stops responding. Theoretically it also works on a normal printer and will fix and clean all oblivious files forgotten by the original firmware developers.  
I also evaluated log messages and fixed issues found on them.

After the execution, **all gcode files** and **graphic miniatures** will be cleaned from your previous print jobs and free space will be at its optimum stand, even better than on the original firmware.

It should be OK to use it on a working printer to optimize space, but at your own risk. Consider the software as a *beta stage*. If you have ways to reflash your eMMC in case of an unrecoverable situation then you should have no fear.

I do not profit from this tool, and you are getting it free and the use means you are accepting the risks. But if you need help use the sf.net or github.com to post issues.


# Requirements

To unbrick a printer, the following requirements are needed:
- Download the tool on the provided link
- A Windows 10/11 Compatible PC
- A regular USB-C data cable


# Unbricking a Printer

Usually a bricked printer does not open the display if it encounters an issue. The following topics will describe the process.


## Starting the Process

Turn your printer on and way at least 2 minutes before starting. Usually a bricked printer still have Linux access on the terminal and the tool will use this way to fix issues that are known to me. 

Then connect the USB-C Cable to your PC and your printer. Windows should detect the connection and eventually install drivers to support the connection.

Now double click the tool and the following image should be displayed:

![unbrick-open.jpg](images/unbrick-open.jpg)

This lists all operations that will be performed on your printer.

To start click the **[Run]** button.

The first attempt may be difficult, because the tool uses a fall-back speed of 115200 BAUD, instead of the normal 1500000 BAUD, because we need an error free connection, which is not always the case at very high speeds.

> *Kill the application if it freezes and try a second time, when the printer finally switches to the desired speed.*


## Fixing Issues

The process is automated and does not require user intervention. The tool shows the progress like this:

![unbrick-run.jpg](images/unbrick-run.jpg)

Please note that the tool displays the available disk space. This is the major source of problems, since a 8GB card is not too much and if it fills up then nothing really works.

> *I discuss steps to upgrade your printer to 32GB in the* [Migrating to a 32GB eMMC](Migrating-to-a-32GB-eMMC) *article.*


## Rebooting Printer

After a minute or so, the process ends and the tool restarts your printer automatically. Is not uncommon that during the boot an automatic *check disk* happens issued by the Linux OS. So the reboot time can be **very long**.

![unbrick-reboot.jpg](images/unbrick-reboot.jpg)


# Appendix: Background Information


TODO
