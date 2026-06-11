# Getting Started with the retro-lgp21 Emulator

The retro-lgp21 emulator is an implementation of the General Precision LGP-21 computer system. The LGP-21 was a binary, transistorized, disk-memory system introduced in 1963. This page describes how to set up and start the emulator.

The emulator runs in a standard graphical web browser. It is written entirely in JavaScript, with HTML and CSS used to define the user interface. The emulator displays a replica of the LGP-21 control panel in your browser window. You operate and interact with the emulated LGP-21 through this control panel and your workstation keyboard. The intent is that you work with the emulator in much the same way you would have with a real LGP-21.


## Quick-start Overview

To set up and use the web-based emulator, you will need to do the following things, which are discussed in more detail in the sections below:

  * Use a suitable web browser &ndash; at present that means Mozilla Firefox, Google Chrome, Apple Safari, or the newer version of Microsoft Edge that is based on WebKit. See the following section on [The Web Browser](#the-web-browser).
  * You can run the emulator from our [hosting site](https://www.phkimpel.us/LGP-21/). Alternatively, you can download and set up the emulator files on a web server that you control. See the following sections on [The Web Server](#the-web-server) and [The Emulator Files](#the-emulator-files).
  * In your web browser, access the **`webUI/LGP21.html`** Home Page on the web server to run the emulator. See the following section on [Starting the Emulator](#starting-the-emulator).
  * For information on configuring the emulator and its input/output devices, see [Configuring the Emulator](#configuring-the-emulator).


## The Web Browser

The retro-lgp21 emulator must be run in a modern web browser, as we are taking advantage of many features in HTLM5, its related DOM APIs, and CSS 3. It should run fine on any reasonably-recent version of the popular modern browsers. It has been tested in Mozilla Firefox, Google Chrome, and Microsoft Edge under Windows, and in Apple Safari under OS X. It may work in Opera but has not be tested. The emulator does not work in Microsoft Internet Explorer or the original versions of Microsoft Edge that are not based on WebKit.

You will need a reasonably powerful workstation for the browser. Emulation of the LGP-21 instructions requires very little, but update of the panels and I/O devices can be graphics-intensive. Any standard PC or laptop manufactured since 2010 should be adequate if it supports a suitably-recent browser. It also helps to have a good-sized display, multiple displays, or both.

### Mobile Devices

Note that the emulator will not work properly in most mobile devices, including smart phones and tablets, as the browsers for those do not support multiple active windows or a continuously-active keyboard. The minimal system configuration _may_ run on tablets and smart phones, but you will need to use an external keyboard.

### Allowing Pop-up Windows

By default, most modern browsers restrict the ability of a web page to open additional windows on the screen. The primary reason for this is to prevent advertisers from opening pop-up windows all over your screen. Depending on its configuration, however, the retro-lgp21 emulator may open one or more pop-up windows. It will not function properly if these windows are blocked from opening. See the [Enabling Pop-up Windows](#enabling-pop-up-windows) section of the Appendix for information on preventing pop-up windows from being blocked by your browser.


## The Web Server

The easiest way to use the emulator is to load it from the web site we have set up on a hosting service. Just point your browser to the following URL:

> https://www.phkimpel.us/LGP-21/

The web server is needed only to load the emulator into your local workstation. Once the emulator is loaded and running, it requires no further access to the server.

If you choose not to use our hosting site, or some other site that is already set up to serve the emulator files, you will need to configure a web server and load the emulator files to it. See the appendix [Setting Up a Web Server](#setting-up-a-web-server) for the necessary information.

The emulator will likely not work properly if run directly from your local file system, although it can be turned into a standalone desktop application using [Electron](https://www.electronjs.org/).


# Starting the Emulator

This section describes how to run the emulator and prepare it to run LGP-21 programs.

To run the emulator from our hosting site:

  * In your browser, access the index page for the site at http://www.phkimpel.us/LGP-21/.
  * Click the "LGP-21 Emulator Home Page" link on that page.

The page at that URL looks like this:

![retro-lgp21 Emulator Site Page](images/lgp21-Site-Page.png)

To run the emulator from another web server:

  * In your browser, navigate to the web site you have set up.
  * Open the `webUI/LGP21.html` page under the URL for the virtual directory you have set up at that site.

Using either method should display the emulator's Home Page:

![retro-lgp21 Emulator Home Page](images/lgp21-Home-Page.png)

On that page, click the blue **Start the Emulator** button.
  > Note: The **Configure System** button is used to modify the emulator's configuration, but the default configuration is usually sufficient in the beginning. See [Next Steps](#next-steps) below for more information.

When you start the emulator, it will overlay the Home Page with the emulator's Control Panel and Flexowriter Panel. Depending on the currently-established configuration, it may open other pop-up windows for I/O devices. These windows may be resized and moved around your screen in any way you wish. That overlay looks like this:

![Emulator Main Page](images/lgp21-Main-Page.png)

When the emulator starts, it automatically "powers on." The contents of memory from the previous time the emulator was shut down will be restored. The internal registers, however, will not be restored &ndash; they were implemented as delay lines, and did not retain their values across a power-off/power-on cycle.

You may _minimize_ the main (Home Page/Control Panel) page and other I/O device windows, but **_do not close them_** &ndash; closing I/O device windows will render those devices unusable until the emulator is restarted, and closing the main window will terminate the emulator and discard any output you may have generated. The emulator _may_ display an alert if you attempt to close its windows, but this is browser-dependent. Most modern browsers will display a close-window alert only if you have previously interacted with the window in some way, e.g., clicked on one of its elements.

In addition, while the emulator is running, minimizing the main window or making another tab active in that window will suspend emulation until the main window is again visible. Current versions of at least Firefox and Chrome slow down the execution of scripts running from minimized windows or inactive tabs, which in turn will cause the emulator to run _very_ slowly. Activating a screen saver or turning off the display may also suspend emulation. Depending on the browser, completely covering the main window with other windows may suspend emulation as well. The emulator will display a pop-up message briefly after it resumes from suspension.


# Next Steps

The default configuration for the emulator includes the Flexowriter typewriter and its integrated paper-tape reader and punch. To modify this default configuration, click the **Configure System** button on the Home Page before starting the emulator. This button is active only when the emulator is "powered off." See [Configuring the Emulator](ConfiguringTheEmulator) for more information.

To shut down the emulator, _DOUBLE-click_ the white **POWER** lamp on the Control Panel. This will stop the processor if it is running, cancel any active I/O operation, and discard any unsaved output. It will, however, preserve the contents of memory until the next time the emulator starts.

For more information on operating the emulator once it is loaded, see these additional wiki pages:

  * [[Configuring the Emulator|ConfiguringTheEmulator]]
  * [[Using the Control Panel|UsingTheControlPanel]]
  * [[Using the Flexowriter|UsingTheFlexowriter]]
  * [[Using the Diagnostic Features|UsingTheDiagnosticFeatures]]
  * The wiki pages for the non-standard I/O devices

The main purpose of the retro-lgp21 emulator is to be able to run LGP-21 software. Some LGP-21 tape images have survived and have been convered into tape-image files. The currently-available object code tapes for these programs can be downloaded from two locations:

* [bitsavers.org](https://bitsavers.org/pdf/generalPrecision/LGP-21/paper_tapes/)
* [Jürgen Müller's LGP-21 site](https://www.e-basteln.de/file/lgp21/LGP-21%20programs.zip), which apparently is derived from the collection at the [Technikum29 museum](https://www.technikum29.de/en/) in Kelkheim/Taunus, Germany, near Frankfurt. The tape images are archived on [their web site](https://www.technikum29.de/de/geraete/LGP21/LGP21_papertapes/) and in a [GitHub repository](https://github.com/technikum29/LGP-21).

There is quite a bit of overlap in the programs available from these three collections.


# Documentation and References

The LGP-21 document archive at [bitsavers.org](https://bitsavers.org/pdf/generalPrecision/LGP-21/) has scans of some manuals for the system. You may wish to refer to the following in particular:

  * [LGP-21 Reference Manual](https://bitsavers.org/pdf/generalPrecision/LGP-21/LGP-21_Reference_Manual_1963.pdf).
  * [LGP-21 Programming Manual](https://bitsavers.org/pdf/generalPrecision/LGP-21/LGP-21_Programming_Manual_1963.pdf).
  * [LGP-21 Maintenance and Training Manual](https://bitsavers.org/pdf/generalPrecision/LGP-21/ESD1060_LGP-21_Maintenance_and_Training_Manual.pdf) (the "MTM" for short).

Since the retro-lgp21 emulator user interface is designed to mimic the Control Panel and Flexowriter of a real LGP-21, you must be somewhat familiar with the way those devices worked. The best guides for this are the Reference and Programming Manuals.

Additional manuals, many in German, are available through [Jürgen Müller's LGP-21 site](https://www.e-basteln.de/computing/lgp21/lgp21-links/#start) and from the [Technikum29 Museum's GitHub site](https://github.com/technikum29/LGP-21/blob/main/manuals/).

The LGP-21 was derived from and is largely compatible with the better-known General Precision LGP-30, although the I/O instructions work differently. Information in many of the [LGP-30 manuals on bitsavers](https://bitsavers.org/pdf/generalPrecision/LGP-30/), as well as LGP-30 software routines that do not do I/O, may be useful with the LGP-21.

Operating and technical information on the Friden Flexowriter is also available from [bitsavers](https://bitsavers.org/pdf/friden/). The Flexowriter was a complex, modular, and customizable device. The LGP-21 used a somewhat specialized variant of the device which is not specifically described in those documents. The closest technical description is in the [Friden Flexowriter Programmatic Technical Manual](https://bitsavers.org/pdf/friden/SP8673R2_Friden_Flexowriter_Programatic_Tech_Man_1962.pdf).


# Appendix


## Enabling Pop-up Windows

This section describes how to enable pop-up windows in your browser to allow the emulator to run successfully.

There are separate windows for each of the non-default I/O devices. The Flexowriter typewriter with its integrated paper tape reader and punch are standard devices that are part main emulator window &ndash; they cannot be removed from the configuration. Implementing other devices as separate windows supports variable configurations, which is especially important if you have a smaller screen. It also allows you to take advantage of multiple screens. You can minimize individual windows if you don't need to see them, and restore them later as necessary.

If windows do not open when you start the emulator, or you get an alert that windows are not opening, you will need to enable pop-ups for the host from which the emulator is loaded. You should only need to do this once for a given host and browser on your workstation.

Most browsers will allow you to completely disable pop-up window blocking, but allowing any page from any origin to open pop-ups by default is usually not a good idea. Most browsers will also allow you to selectively allow or disallow pop-ups based on the host name from which the page originated. If you are using our hosting server, that host name is `www.phkimpel.us`. If you are running the emulator from a local web server on your workstation, the host name is usually `localhost` or the loop-back IP address, `127.0.0.1`.

  * In Google Chrome, open the Settings tab from the menu. On that tab, select "Privacy and Security" from its menu, then select "Site settings" from the list of options that displays. Scroll down the list of settings and click the entry for "Pop-ups and redirects." On the resulting display, under "Allowed to use pop-ups and redirects," you can add host names in fully-qualified format, e.g., "https://www.phkimpel.us", including "www." if necessary.
  * In Mozilla Firefox, open the Settings tab from the menu. On that tab select "Privacy & Security" from the list on the left. On the right side of that tab, scroll down to "Permissions" and find the line for "Block pop-up windows." The check box on that line controls the global pop-up setting for the browser. If it is ticked, click the **Exceptions...** button to the right. That will open a dialog on which you can enter host names and indicate they are allowed to open pop-ups.
  * In Microsoft Edge, open the "Settings" tab from the menu. On that tab, select "Cookies and site permissions" from its menu, and from the resulting list select "Pop-ups and redirects." On the view that opens you can add host names that are allowed to open pop-ups, using the same format as for Chrome.
  * In Apple Safari for OS X, go to the site where the emulator is hosted and display the Home Page, but don't start the emulator yet. Open the Safari Preferences panel and click on the "Websites" tab. In the list on the left of that tab select "Pop-up Windows." In the list on the right of that tab, under "Currently Open Websites," you should see the host name for the emulator's site, probably with a setting of "Block and Notify." Change that to "Allow." The global setting for the browser is below that list: "When visiting other websites." You will normally want to set that to "Block and Notify."


## Setting Up a Web Server

This section describes setting up and configuring a web server to host the retro-lgp21 emulator.

### Using Your Own Server

If you use your own web server, it can run on your local workstation and serve files from there, or you can access some other server remotely over the Internet.

If you need a small, simple web server to host the emulator locally, we have had good success with **mongoose** (https://github.com/cesanta/mongoose). It can run on the same workstation as your browser to serve the emulator files using the loop-back port (localhost or 127.0.0.1). Versions are available from [mongoose.ws](https://mongoose.ws/binary/) that run under Windows, Linux, UNIX, and Mac OS. It is easy to set up.

### The Emulator Files

Unless you are running your web server on the same workstation as your web browser, you do not need to download or store the emulator scripts on your workstation. You load it as you would any other web page.

If you want to set up your own web server, the easiest way to obtain the emulator files is to download them from [our GitHub project repository](https://github.com/pkimpel/retro-lgp21). You can clone the project with Git or Subversion, or download a ZIP archive of the files. To do this, click the green **Code** button on the right-hand side of the page and select **Download ZIP**:

![GitHub Download](images/GitHub-Clone-Download.png)

The emulator is hosted in two directories of files:

  * **`emulator/`** contains the Processor and Disk modules, plus various utility modules.
  * **`webUI/`** contains everything else you need to run the system. In particular, it contains the Control Panel user interface and the peripheral device drivers.

A third directory, **`software/`**, contains source and object code for the software projects and miscellaneous utilities that have been developed with the emulator. These are described in other wiki articles and the `README` files embedded within their directories.

A fourth directory, **`webSite/`**, contains the web pages for the hosting site. You are welcome to use these if you wish. The Home Page for the hosting site is `index.html` and must be located at the root of the project files. Use the "LGP-21 Emulator Home Page" link on that page to run the emulator.

### Establish the Web Server

The general steps to set up the emulator files are:

  1. Create a new virtual directory for the web server, e.g., `/retro-lgp21/`, to hold the emulator files.
  1. Download the emulator release as described above.
  1. Place the files in the directory on your server's file system to which the virtual directory is mapped. You will need the files from at least the **`emulator/`** and **`webUI/`** directories. Those directories must reside at the root of the virtual directory.
  1. If you choose to use the **`webSite/`** files, that directory and the `index.html` file must also be at the root of the virtual directory.
  1. To support the web fonts used by the emulator and hosting site, you may need to create a MIME-type mapping in the web server configuration for at least one of the following file extensions:
     * `.woff` to `application/font-woff`
     * `.ttf` to `application/font-sfnt`
