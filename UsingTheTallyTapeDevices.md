# Using the Tally Tape Devices

The LGP-21 supports two optional paper-tape devices, the Tally Model 141 Paper Tape Reader and the Tally Model 151 Paper Tape Punch. Both devices operate at a speed of 60 frames per second. They can be used as a faster alternative to the 10 frame/second reader and punch on the Flexowriter.

Neither device is included in the system configuration by default. To use them, you must first select them to be included in the configuration. See the [[Configuring the Emulator|ConfiguringTheEmulator]] page for details.

Prior to the availability of the Tally devices in emulator version 0.15, input and output instructions using the Tally device codes were automatically redirected to the Flexowriter. Any emulator instances that were initialized prior to version 0.15 will not have the Tally equipment in their configuration, but will continue to redirect Tally device codes to the Flexowriter. To use the Tally devices, you will need to explicitly include them in the configuration.

The ability to redirect Tally device codes to the Flexowriter remains as an option in the system configuration.


## Using the Tally 141 Paper Tape Reader

The Tally 141 tape reader is a very simple device. When included in the system configuration, it opens as a separate pop-up window on your workstation's display. The device looks like this:

![LGP-21 Tally 141 Paper Tape Reader Device](images/lgp21-Tally-Tape-Reader-Window.png)

Left-to-right and top-to-bottom, the window has the following items:

  * A "3-bar"("hamburger") menu icon, <img src="https://github.com/pkimpel/retro-lgp21/blob/main/webUI/resources/icons8-menu-24.png" height="16">.
  * A **FORWARD** button to manually move the tape image forward.
  * A **REWIND** button to manually move the tape image backward.
  * A progress meter to indicate the relative amount of data left to read in the reader's internal buffer.
  * A text box that displays alphanumeric codes for the most recent tape frames read.

These items are described in the following sections.


### Tally Tape Reader Menu

The reader has a few simple controls. To access them, open its menu by clicking the 3-bar icon, <img src="https://github.com/pkimpel/retro-lgp21/blob/main/webUI/resources/icons8-menu-24.png" height="16">, in the upper-left corner of the window. The window will enlarge slightly to show the menu. The menu for the Tally reader is similar to that for the Flexowriter tape reader.

![LGP-21 Tally Tape Reader menu](images/lgp21-Tally-Tape-Reader-Menu.png)

The menu contains the following controls:
  - **Auto** &ndash; this pull-down list selects the format of tape-image files to be loaded, as discussed next.
  - **UNLOAD** &ndash; clicking this button will empty the reader's internal buffer.
  - **CLOSE** &ndash; clicking this button will close the menu.

Between the pull-down list and **UNLOAD** button is some text that shows the current status of the buffer. This will read "Buffer Empty" if no tape-image data is presently loaded, otherwise it will read "Buffer _remaining_/_length_", where _remaining_ is the number of characters left unread in the buffer and _length_ is the total number of characters in the buffer. The difference between an empty buffer and one where _remaining_ is zero is that in the latter case the buffer can be rewound, as discussed in the [Progress Meter](#the-progress-meter) section below.

To load the tape reader, open the menu and select the format for the tape image from the pull-down list, then click the file picker's **Browse** or **Choose Files** button and select one or more image files from your local system. The contents of the file(s) will be loaded into the reader's internal buffer. _You must select the format before selecting a file_.

The pull-down list offers following tape-image format options:
  - **Auto** &ndash; loads the tape image according to the format specified by the file name extension. The reader recognizes extensions `.ptp` and `.ptx`. All other extensions are treated as an error and will cause the load to be aborted.
  - **.ptp** &ndash; loads the tape image as a binary format with one tape frame per byte, regardless of the actual format of the data in the file.
  - **.ptx** &ndash; loads the tape image as text where the tape frames are represented by ASCII characters, regardless of the actual format of the data in the file.

See [Paper Tape Image Files](UsingTheFlexowriter#paper-tape-image-files) in the Flexowriter wiki page Appendix for details on these image file formats.

Selecting one or more files initiates the load. The menu will remain open for about three seconds after that and then close automatically.

You can load multiple tape-image files into the reader. They will be concatenated into the reader's buffer in the order loaded and will thereafter behave as one long tape image.
  - When loading as **Auto**, each file is loaded according to its file name extension. If any selected file does not have an extension of `.ptp` or `.ptx`, all selected files are rejected and no load takes place. The reader will display an alert listing the files with invalid extensions.
  - When loading as one of the specific formats, each file is loaded as that format, regardless of its extension.

Note, however, that when you select multiple files at once in the file picker control, the order in which those files are loaded is determined by the operating system and browser being used. If you need to control the order of the image data in the buffer, select the files one at a time with separate invocations of the file picker.

Selecting tape-image files appends their contents to the reader's internal buffer.
  - Loading one or more new tape images into the reader once any existing image data in the buffer has been read to its end discards the existing image data before appending the new image data to the buffer.
  - Otherwise, the new images are appended to the existing data in the buffer. Once one or more image files are loaded into the reader, the only way to remove them and completely clear the buffer is by clicking the reader menu's **UNLOAD** button.

Attempting to read from the tape reader with an exhausted input buffer or no tape image loaded causes the reader to hang. If an Input instruction is executing, that instruction will also be suspended. At that point, there are two options:
  1. Click the **<span style="white-space:nowrap">I/O</span>** lamp on the Control Panel to cancel the <span style="white-space:nowrap">I/O</span>. The input instruction will be terminated, the A register will be cleared, and the Processor will be left in a halted state.
  2. Load additional paper-tape image data into the reader. This will automatically restart the reader and resume sending tape codes to the LGP-21.


### The FORWARD and REWIND Buttons

Two buttons on the tape reader window allow you manually to position where the next tape code will be read from the reader's buffer. This is analogous to moving a physical tape forward or backward in the reader.

The **FORWARD** button moves the tape image in the forward direction from its current position. Each click of the button will advance the image by one frame. Clicking and holding the button down will advance the tape continuously as long as the button is held down. The speed of continuous advance will start at about four frames/second and gradually increase the longer you hold the button down until it reaches a maximum of 60 frames/second. This behavior allows you to move the tape slowly for fine adjustments over a short range of frames and faster over a long range of frames.

The **REWIND** button works similarly to the **FORWARD** button, but in the opposite direction. When you first click the button, a backward-pointing arrow (&#x2BC7;) will be placed in the tape view text box described below to indicate reverse motion. The tape codes that are skipped over will display in the text box discussed below, but of course will display in reverse order from their sequence in the tape image. When you release the button, a forward-pointing arrow (&#x2BC8;) will be placed in the text box to indicate that the backward motion has stopped and that any subsequent characters displayed are the result of forward motion.


### The Progress Meter

Below the two buttons is a meter bar that shows how much data is left in the reader's internal buffer. After loading one or more tape image files into the buffer, the shaded portion of the bar will be all the way to the right. As tape codes are read from the buffer, the bar will diminish to the left in proportion to the amount of data remaining in the buffer.

The Tally tape reader has the ability to rewind tapes, as discussed above, but that method can be relatively slow. Being able to restart from the beginning of a tape image is occasionally useful, however, so the emulator provides a shortcut method &ndash; double-clicking the progress meter will reset the reader to the beginning of its internal buffer and reset the progress meter to show a full buffer.


### The Reader Tape View Text Box

Below the progress meter is a text box that displays the most recently-read tape codes using the characters in the "PTX Image ASCII Char" column of the table in the [LGP-21 Tape Code](UsingTheFlexowriter#lgp-21-tape-code) section of the Flexowriter wiki page. As tape codes are read or skipped in either the forward or reverse direction, their representative characters will appear at the right end of this text box and scroll horizontally to the left as new codes are read. Codes that scroll off the left end of the text box are discarded.

This text box is intended only to advise you where the tape image is currently positioned for reading and what has been recently read.


### Using PIR with the Tally Paper Tape Reader

PIR v2 (the Program Input Routine, J1-10.1) supports the loading of tapes from either the Flexowriter or Tally tape reader. PIR defaults to the Flexowriter reader each time it is started via a branch to address 0000 and after it stops on error conditions.

To switch PIR to use the Tally tape reader, start the program and enter an Input Device Select command of the form `S0000000'`. Then load the desired tape image(s) into the Tally tape reader. PIR will remain configured to use the Tally reader until it is restarted or it stops due to an error condition. To revert to using the Flexowriter tape reader, use the command `S0000200'`.

The command is typically entered from the Flexowriter's typewriter, but can also be included in a tape image, as for other PIR commands.


## Using the Tally 151 Paper Tape Punch

The Tally 151 tape punch is a very simple device. When included in the system configuration, it opens as a separate pop-up window on your workstation's display. The device looks like this:

![LGP-21 Tally 141 Paper Tape Punch Device](images/lgp21-Tally-Tape-Punch-Window.png)

Left-to-right and top-to-bottom, the window has the following items:

  * A "3-bar "menu icon, <img src="https://github.com/pkimpel/retro-lgp21/blob/main/webUI/resources/icons8-menu-24.png" height="16">.
  * A **TAPE FEED** button to manually output Tape Feed (blank tape) codes.
  * A text box that displays alphanumeric codes for the most recent tape frames punched.

These items are described in the following sections.

As tape codes are received from the LGP-21, they are stored in an internal buffer. The menu described below has buttons that allow you to extract the buffered punch data in a few different forms.

The capacity of the punch buffer is 262,143 tape codes, over an hour of punching and almost 2200 feet (660m) of tape. If this limit is exceeded, the punch will go not ready and the border of the text box of recently-punched characters will turn red. The only cure for this is to clear the tape buffer from the punch menu described below. You may wish to save the existing contents of the buffer before clearing it.


### Tally Tape Punch Menu

The punch has a few simple controls. To access them, open its menu by clicking the 3-bar icon, <img src="https://github.com/pkimpel/retro-lgp21/blob/main/webUI/resources/icons8-menu-24.png" height="16">, in the upper-left corner of the window. The window will enlarge slightly to show the menu. The menu for the Tally punch is similar to that for the Flexowriter tape punch.

![LGP-21 Tally Tape Punch menu](images/lgp21-Tally-Tape-Punch-Menu.png)

  - **Save PTX** &ndash; Converts the punch buffer to the `.ptx` ASCII text image format and displays a standard file-save dialog to store the image on your local system.

  - **Save PTP** &ndash; Converts the image buffer to the `.ptp` binary image format and displays a standard file-save dialog to store the image on your local system.

  - **Extract** &ndash; Opens a temporary window and copies the contents of the image buffer to that window as ASCII text, similar to the `.ptx` image format. From that temporary window you can save the contents of the window to a file or copy/paste the data into another program. Most browsers will allow you to print the text using a menu item or the `Ctrl-P` keys or their equivalent. If you save the window, _make sure that you save as **text**_, not HTML. When you are finished, simply close the temporary window.

  - **Clear** &ndash; Clears the punch image buffer and closes the panel.

  - **Close** &ndash; Simply closes the panel.

See [Paper Tape Image Files](UsingTheFlexowriter#paper-tape-image-files) in the Flexowriter wiki page Appendix for details on the image file formats.

Saving or extracting the image buffer does not alter the contents of the buffer. Thus, you can save the buffer in multiple formats if desired. Each of the save dialogs provides a default file name with the appropriate extension, which you can change before saving. If your browser saves the file without opening a dialog, check your browser settings &ndash; there should be an option to select where downloads are to be saved.


### The Tape Feed Button

The **TAPE FEED** button can be used to punch Tape Feed codes, which on a real tape are blank frames with only a sprocket hole. Sequences of these codes are typically used to generate a length of blank tape for a leader or trailer, or to separate files or programs on a tape. They are ignored when read back into the LGP-21.

This button works in a manner similar to that of the tape reader's **FORWARD** button. Each click of the button will punch one Tape Feed frame. Clicking and holding the button down will punch codes continuously as long as the button is held down. The speed of continuous punching will start at about four frames/second and gradually increase the longer you hold the button down until it reaches a maximum of 60 frames/second.


### The Punch Tape View Text Box

The text box displays the most recently punched tape codes using the characters in the "PTX Image ASCII Char" column of the table in the [LGP-21 Tape Code](UsingTheFlexowriter#lgp-21-tape-code) section of the Flexowriter wiki page. As new codes are punched, their representative characters will appear at the right end of this text box and scroll horizontally to the left as new codes are read. Codes that scroll off the left end of the text box are discarded.
