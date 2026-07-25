# Using the Flexowriter

The primary input/output device used with the LGP-21 was a Friden Flexowriter. This was a heavy-duty electric typewriter with an integrated paper-tape reader and punch. Its components all operated at a speed of approximately 10 characters per second. It looked like the image below. The paper-tape reader is attached to the left-front of the unit, next to the keyboard; the punch is behind the reader, under the carriage.

![LGP-21 Flexowriter Device](images/lgp21-Flexowriter-Image.jpg)

In the emulator, the Flexowriter is displayed in the lower frame of the same window as the Control Panel and looks like this:

![LGP-21 Typewriter Panel](images/lgp21-Flexowriter-Window.png)

The Flexowriter was a complex device. It could be used off-line as an ordinary electric typewriter, or to prepare punched paper tape, or to list paper tapes on its printer. When on-line to the LGP-21, it could print data sent to it by software running in the computer and transmit data to the computer. Data sent to the computer could come from the keyboard or the paper-tape reader, but not both at the same time. Data output from the computer could optionally be punched on paper tape.

Effectively, the Flexowriter was an electromechanical router between the keyboard, printer, paper-tape reader, paper-tape punch, and the LGP-21. This diagram shows the relationship among the Flexowriter components:

![Flexowriter Components](images/Flexowriter-Components.png)

For the Flexowriter variant used with the LGP-21, all data input to the device (from keyboard, paper-tape reader, or LGP-21) was printed. Optionally, data from the keyboard or tape reader could also be output to the paper-tape punch, the LGP-21, or both simultaneously. The selection of output devices was controlled by switches (termed "levers") on the front of the device.

On paper tape and when communicating with the LGP-21, the Flexowriter encoded individual characters as 6-bit binary numbers. This set of binary codes is called "tape code" in the LGP-21 documentation. See the [LGP-21 Tape Code section](#lgp-21-tape-code) in the Appendix below for details on this code.

The Flexowriter frame is organized vertically into four sections:
  1. The control switches ("levers") that perform various functions concerned with reading tapes, punching tapes, and communicating with the LGP-21. These are discussed later.
  1. The shift-case and ribbon-color controls, discussed in the next section.
  1. Controls for the paper-tape reader and punch.
  1. The paper area for the typewriter, discussed in the next section.


## The Typewriter Component

The typewriter component is composed of the keyboard and printing mechanism. In the emulator, you use your workstation keyboard to enter data into the Flexowriter. Note, however, that in order to sense your keystrokes the window containing the Flexowriter must have "the focus," i.e., it must be the currently-selected window on your display.

The lower portion of the Flexowriter frame represents the paper of the printing mechanism. All data entering the Flexowriter will be output to this paper area. The upper portion of the Flexowriter frame containing its controls is of fixed height, but the height of the paper area will vary as the window containing the Flexowriter frame is resized vertically.

The width of the paper area (and the containing Flexowriter frame) will also vary as the width of its window is resized horizontally, but within limits. The frame will not expand horizontally farther than is necessary to show the configured carriage width (see next). It will not shrink horizontally below about 55 columns.

If the paper area is too small to show the full width or height of the printed text, it will scroll horizontally and vertically as necessary. The capacity of the paper area is 10,000 lines of print (about 165 single-spaced pages or 12 hours of printing). Once this limit is exceeded, the oldest lines will be silently discarded.


### Typewriter Configuration

A variety of typewriter carriage widths were available for the Flexowriter. The emulator models a variable-width carriage of from 32 to 255 columns. The characteristics of the typewriter are specified in the [[system configuration|ConfiguringTheEmulator]] by the following parameters. These options can be changed on the [Typewriter Menu](#typewriter-menu) while the emulator is running:

  - **Margin Left** is the 1-relative column in which printing will begin on a line. Specifying a value less than 1 is taken as 1 and indicates no margin. The default is no margin.
  - **Columns** is the number of printable columns _beyond the left margin_. Values less than `32` are taken as `32`. The total width of a print line is therefore (`Margin-Left + Columns - 1`) and must not exceed 255. The default is 132 columns.
  - **Tab Stops** are specified as a comma-delimited list of 1-relative column numbers. Spaces on either side of the commas are optional. Tab stops must be in ascending order. Stop numbers are relative to column 1 on the carriage and not to the left margin. Any tab stops at or before the left margin, or beyond the configured total line width, are ignored. By default, tab stops are set at every five columns (i.e., 6, 11, 16, 21,... 126), but you can set as many stops as desired.

The typewriter carriage will automatically advance to the next line and return to the left margin when either printing or tabulation would cross the right margin column, i.e., at Margin-Left + Columns.


### Shift and Ribbon Color Controls

![LGP-21 Flexowriter Miscellaneous Controls](images/lgp21-Flexowriter-Misc-Controls.png)

Instead of a shift key that you held down to generate upper-case letters and some special characters, the Flexowriter had "Upper-Case" and "Lower-Case" keys that operated more like a Shift-Lock mechanism. The 6-bit tape code used by the Flexowriter was insufficient to represent all of the character glyphs the device supported, so two codes were assigned to raise and lower the type basket. The Upper- and Lower-Case keys simply generated those shift codes and changed the position of the type basket.

Modern workstation keyboards do not support that shift model conveniently, and many of the special characters are on different keys than on the Flexowriter keyboard, so in the emulator, you just type normally. Internally, the emulated Flexowriter will determine the appropriate shift-state for each character and automatically generate Upper-Case and Lower-Case codes as necessary. Because each code requires a separate 0.1-second mechanical cycle, you may see a small delay between completing your keystroke and the appropriate glyph appearing in the paper area. <!-- The emulated Flexowriter implements a one-key rollover. -->

The current shift state of the printing mechanism is shown immediately below the left-hand group of lever switches as a pair of radio buttons labeled **lower** and **UPPER**. The selected button indicates the current upper/lower case state. You can click the buttons or their labels to toggle the shift state, but that may be overridden the next time you press a key. Clicking either button does not generate a shift code. The system initializes the Flexowriter in the lower-case state.

Like all typewriters, the Flexowriter printed by having its metal typefaces strike an inked ribbon that ran immediately in front of the paper. Like many typewriters, the Flexowriter supported a two-color ribbon, with the lower half usually black and the upper half some other color, often red. One of the tape codes was assigned to change the ribbon color.

The emulated Flexowriter supports this feature and will print in black or red, with black being the default. You can toggle the ribbon color by typing a circumflex character, `^`, which will generate the Color-Shift tape code.

Below the right-hand group of lever switches, two radio buttons labeled **BLACK** and **RED** indicate the current ribbon color. You can click a button or its label to change the current printing color, but this does not generate a Color-Shift code. The ribbon color defaults to black.

### Other Typewriter Controls

Below the white **MANUAL INPUT** lamp (see [The Lever Switches](#the-lever-switches) below) is a number. This the current column to which the carriage is positioned and where the next character will be output.

On the far right of the Flexowriter frame, across from the ribbon-color controls, is a right-pointing arrow. This arrow is normally gray, but it will turn green when an Input instruction addressed to the Flexowriter from, the LGP-21 is active. It will revert to gray when the Input instruction terminates.


### Typewriter Menu

The contents of the paper area can be printed, saved, or cleared using a menu of buttons that is normally hidden. The menu also allows you to change the typewriter configuration of left margin, carriage width, and tab stops.

To display this menu, click the "3-bar"("hamburger") menu icon, <img src="https://github.com/pkimpel/retro-lgp21/blob/main/webUI/resources/icons8-menu-24.png" height="16" style="opacity:0.5">, in the upper-right of the paper area. This will open a small panel on top of that icon with buttons to control the typewriter output buffer:

![LGP-21 Typewriter Menu](images/lgp21-Flexowriter-Typewriter-Menu.png)
  - **Extract** &ndash; Opens a temporary window and copies the contents of the typewriter output buffer to that window. From that temporary window you can save the contents of the window to a file or copy/paste the data into another application. If you save directly from the window, _make sure that you save as **text**_, not HTML. When you are finished, simply close the temporary window.

  - **Print** &ndash; Displays a standard print dialog to print the contents of the buffer to a local device. Most modern browsers also have an option to print to a PDF file.

  - **Save** &ndash; Displays a standard save-file dialog to save the buffer contents as a text file on your local system. The dialog provides a default name, which you can change before saving. If your browser saves the file without opening a dialog, check your browser settings &ndash; there should be an option to select how downloads are to be saved.

  - **Clear** &ndash; Clears the typewriter paper area and closes the panel.

  - **Close** &ndash; Validates any changes to the configuration fields below and closes the panel.

Below the buttons are three fields for the typewriter configuration. These configuration fields can be changed at any time, but it is best to make changes when the typewriter is not actively printing.
  - **Margin Left** &ndash; the 1-relative column in which printing will begin on a line. Specifying a value less than `1` is taken as `1` and specifies no margin.

  - **Columns** &ndash; the number of printable columns beyond the left margin. Values less than `32` are taken as `32`. The total width of a print line is therefore `Margin-Left + Columns - 1` and must not exceed 255.

  - **Tab Stops** &ndash; specifies a list of 1-relative column numbers. Tab stops must be in ascending order. Stop numbers are relative to column 1 on the carriage and not to the left margin. Any tab stops at or before the left margin, or at or beyond the configured total line width, are ignored.


## The Lever Switches

At the top of the Flexowriter frame are eight dark blue switches, termed "levers," arranged in two groups of four. They work like paddle switches. Between the two groups is a white lamp labeled **MANUAL INPUT**.

![LGP-21 Flexowriter Lever Switches](images/lgp21-Flexowriter-Lever-Switches.png)

The lever switches control functions of the Flexowriter related to the paper-tape reader and punch, as well as communication with the LGP-21. Some levers latch when pushed down, others work like momentary-contact push buttons. From left to right, the levers are labeled as follows:

  - **COND STOP** &ndash; When this latching lever is up, a Conditional-Stop (`'`) code read by the tape reader will stop the reader.
    - This lever is normally used only when printing or copying tapes locally.
    - If the Flexowriter is in the process of sending data to the LGP-21 in response to an Input instruction, reading the stop code will also terminate that Input instruction.
    - When the lever is latched down, Conditional-Stop codes will not stop the reader, something that generally should not be done when sending data to the LGP-21, because once the stop code is sent, the LGP-21 will no longer be listening until it executes another Input instruction addressing the Flexowriter.
    - This lever has no effect on whether Conditional-Stop codes are sent to the LGP-21 from either the tape reader or the keyboard.

  - **START READ** &ndash; When this momentary lever is pressed, the tape reader is placed in a "started" state.
    - If the LGP-21 has not executed an Input instruction addressing the Flexowriter, pressing this lever will begin reading the tape and printing its codes locally.
      - If the tape punch is enabled (see **PUNCH ON** below), valid codes read from the tape will be echoed to the punch as well.
      - Reading will proceed until a Conditional-Stop code is sensed (providing the **COND STOP** lever is up) or the **STOP READ** or **START COMP** lever is pressed.
    - If the LGP-21 has executed an Input instruction addressing the Flexowriter and the **MAN INPUT** lever is up, the tape reader should automatically start reading and sending codes to the LGP-21 until a Conditional-Stop code is sensed.
      - The codes read will also be printed.
      - If the **PUNCH ON** lever is down, the codes will be copied to the punch.
      - It should not be necessary to press the **START READ** button when the LGP-21 executes an Input instruction unless there is no tape in the reader or its tape has already been read to the end. In that case, the <span style="white-space:nowrap">I/O</span> is left hanging. You can load a tape image into the reader and press **START READ** to allow the <span style="white-space:nowrap">I/O</span> to continue or click the **<span style="white-space:nowrap">I/O</span>** lamp on the Control Panel to cancel the <span style="white-space:nowrap">I/O</span>.

  - **STOP READ** &ndash; When this momentary lever is pressed, the reader is taken out of the "started" state.
    - If the reader is presently reading, it stops.
    - If an Input instruction to the Flexowriter was in process, pressing **STOP READ** will cause the Input instruction to be terminated and the LGP-21 to continue execution with the next instruction in sequence.
    - Subsequent Input instructions will start the reader again automatically if the **MAN INPUT** lever is up.

  - **PUNCH ON** &ndash; When this latching lever is down, any input into the Flexowriter &ndash; from keyboard, tape reader, or the LGP-21 &ndash; is copied to the tape punch in addition to being printed. This lever being in the down position is the only way the Flexowriter will punch tape.

  - **TAPE FEED** &ndash; When this momentary lever is pressed, and provided the **PUNCH ON** lever is down, one Tape-Feed code will be punched.
    - This generates "blank tape," which is ignored by the tape reader when the tape is read back in. Tape Feed codes are never printed.
    - A Tape-Feed code consists of no punches except the small sprocket hole. It was used to generate lengths of leader or trailer on the tape or to provide a visible separation between files on a tape.
    - If the lever is held down for more than a quarter-second, the punch will generate Tape-Feed codes at a 10 character/second rate until the lever is released.

  - **CODE DELETE** &ndash; When this momentary lever is pressed, and provided the **PUNCH ON** lever is down, one Delete code will be punched.
    - This code is ignored by the tape reader when the tape is read back in. Delete codes are never printed.
    - A Delete code consists of all six punches plus the small sprocket hole. It was used to over-punch a frame that was punched in error, and is sometimes called the "rubout" code.
    - If the lever is held down for more than a quarter-second, the punch will generate Delete codes at a 10 character/second rate until the lever is released.
    - Note that on a real Flexowriter you had to simultaneously press both the **CODE DELETE** and **TAPE FEED** levers to get repeated Delete codes punched, but clicking two items simultaneously is not possible with most pointing devices, so in the emulator **CODE DELETE** repeats by itself.

  - **MAN INPUT** &ndash; When this latching lever is down, the tape reader will not start. It is usually used to prevent the tape reader from starting automatically when you wish to respond to an Input instruction from the keyboard.
    - If this lever is down when an Input instruction is issued to the Flexowriter, the **MANUAL INPUT** lamp will light, the tape reader will _not_ begin reading (even if it is in the "started" state), and only input from the keyboard will be accepted.
    - If an Input instruction is issued to the Flexowriter with this lever up, the **MANUAL INPUT** lamp will not light and the reader will begin reading if its buffer is not empty or at its end.
    - In the absence of an active Input instruction, this lever being down simply disables the tape reader and allows input only from the keyboard.
    - If the lever is changed from an up to a down position while the reader is operating, the reader will stop. If an Input instruction is currently active, the instruction will be suspended, but it can be resumed by typing on the keyboard. If the lever is changed from down to up, input from the reader can be resumed by pressing **START READ**.
    - Input from the keyboard is always accepted, although it is not a good idea to type on the keyboard while the reader is operating as the results will be unpredictable.

  - **START COMP** &ndash; This momentary lever has exactly the same function as the **STOP READ** lever.

The state of the latching levers **COND STOP**, **PUNCH ON**, and **MAN INPUT** are preserved across emulator restarts. All other levers reset to the up position when the emulator is "powered on."

> **Note:** There is presently some uncertainty on exactly how the **START READ**, **STOP READ**, and **MAN INPUT** levers interact. The preceding comments describe how the emulator works as of version 0.14, but this is subject to change once more research on the inner workings of the Flexowriter has been completed.


## The Tape Reader Component

The paper-tape reader is shown above the paper area of the Flexowriter frame on the left, as a small panel with a 3-bar icon and a progress bar showing how much of the current tape-image buffer is yet to be read. The bar is extended all the way to the right after the reader has been loaded with one or more tape images. It shrinks toward the left as codes are read from the buffer. The following image shows the reader with a nearly-full buffer.

![LGP-21 Flexowriter Tape Reader Panel](images/lgp21-Flexowriter-Tape-Reader-Panel.png)

The reader has a few simple controls. To access them, open its menu by clicking the 3-bar icon, <img src="https://github.com/pkimpel/retro-lgp21/blob/main/webUI/resources/icons8-menu-24.png" height="16">, to the left of the progress bar.

![LGP-21 Flexowriter Tape Reader menu](images/lgp21-Flexowriter-Tape-Reader-Menu.png)

The menu contains the following controls:
  - **Auto** &ndash; this pull-down list selects the format of tape-image files to be loaded, as discussed next.
  - **UNLOAD** &ndash; clicking this button will empty the reader's internal buffer.
  - **CLOSE** &ndash; clicking this button will close the menu.

Between the pull-down list and **UNLOAD** button is some text that shows the current status of the buffer. This will read "Buffer Empty" if no tape-image data is presently loaded, otherwise it will read "Buffer _remaining_/_length_", where _remaining_ is the number of characters left unread in the buffer and _length_ is the total number of characters in the buffer. The difference between an empty buffer and one where _remaining_ is zero is that in the latter case the buffer can be rewound, as discussed below.

To load the tape reader, open the menu and select the format for the tape image from the pull-down list, then click the file picker's **Browse** or **Choose Files** button and select one or more image files from your local system. The contents of the file(s) will be loaded into the reader's internal buffer. _You must select the format before selecting a file_.

The pull-down list offers following tape-image format options:
  - **Auto** &ndash; loads the tape image according to the format specified by the file name extension. The reader recognizes extensions `.ptp` and `.ptx`. All other extensions are treated as ~~if they were `.ptp`~~ an error and will cause the load to be aborted.
  - **.ptp** &ndash; loads the tape image as a binary format with one tape frame per byte, regardless of the actual format of the data in the file.
  - **.ptx** &ndash; loads the tape image as text where the tape frames are represented by ASCII characters, regardless of the actual format of the data in the file.

See [Paper Tape Image Files](#paper-tape-image-files) in the Appendix for details on these image file formats.

Selecting one or more files initiates the load. The menu will remain open for about three seconds after that and then close automatically.

You can load multiple tape-image files into the reader. They will be concatenated into the reader's buffer in the order loaded and will thereafter behave as one long tape image.
  - When loading as **Auto**, each file is loaded according to its file name extension. If any selected file does not have an extension of `.ptp` or `.ptx`, all selected files are rejected and no load takes place. The reader will display an alert listing the files with invalid extensions.
  - When loading as one of the specific formats, each file is loaded as that format, regardless of its extension.

Note, however, that when you select multiple files at once in the file picker control, the order in which those files are loaded is determined by the operating system and browser being used. If you need to control the order of the image data in the buffer, select the files one at a time with separate invocations of the file picker.

Selecting tape-image files appends their contents to the reader's internal buffer.
  - Loading one or more new tape images into the reader once any existing image data in the buffer has been read to its end discards the existing image data before appending the new image data to the buffer.
  - Otherwise, the new images are appended to the existing data in the buffer. Once one or more image files are loaded into the reader, the only way to remove them and completely clear the buffer is by clicking the reader menu's **UNLOAD** button.

The Flexowriter tape reader did not have the ability to rewind tapes &ndash; instead you removed the tape from the reader and repositioned it by hand.
Being able to restart from the beginning of a tape image is occasionally useful, however, so the emulator provides a method &ndash; double-clicking the progress meter will reset the reader to the beginning of its internal buffer and reset the progress meter to show a full buffer.

Attempting to read from the paper-tape reader with an exhausted input buffer or no tape image loaded causes the reader to hang. If an Input instruction is executing, that instruction will also be suspended. At that point, there are three options:
  1. The Input instruction can be terminated normally by typing the Conditional-Stop code (`'`) on the keyboard. The LGP-21 will continue execution with the next instruction in sequence.
  2. The instruction can also be terminated by clicking the **<span style="white-space:nowrap">I/O</span>** lamp on the Control Panel to cancel the <span style="white-space:nowrap">I/O</span>. This will clear the A register and leave the Processor in a halted state.
  3. Load additional paper-tape image data into the reader and press the **START READ** lever switch. This will restart the reader and resume sending tape codes to the LGP-21.


## The Tape Punch Component

The paper-tape punch is shown above the paper area of the Flexowriter frame, on the right, as a small panel with a 3-bar icon and a text box. The text box displays the most recently punched tape codes using the characters in the "PTX Image ASCII Char" column of the table in the [LGP-21 Tape Code](#lgp-21-tape-code) section below. The characters in the text box will shift to the left as new codes are punched.

As tape codes are received from the LGP-21, they are stored in an internal buffer. The menu described below has buttons that allow you to extract the buffered punch data in a few different forms.

The capacity of the punch buffer is 262,143 tape codes, about seven hours of punching and almost 2200 feet (660m) of tape. If this limit is exceeded, the punch will go not ready and the border of the text box of recently-punched characters will turn red. The only cure for this is to clear the tape buffer from the punch menu described below. You may wish to save the existing contents of the buffer before clearing it.

![LGP-21 Flexowriter Tape Punch Panel](images/lgp21-Flexowriter-Tape-Punch-Panel.png)

The tape punch operates only when the **PUNCH ON** lever is down. See the discussion on the **PUNCH ON**, **TAPE FEED**, and **CODE DELETE** levers above for details.

The punch has a few simple controls. To access them, open its menu by clicking the "3-bar" icon, <img src="https://github.com/pkimpel/retro-lgp21/blob/main/webUI/resources/icons8-menu-24.png" height="16">, to the right of the text box.

![LGP-21 Flexowriter Tape Punch menu](images/lgp21-Flexowriter-Tape-Punch-Menu.png)

  - **Save PTX** &ndash; Converts the punch buffer to the `.ptx` ASCII text image format and displays a standard file-save dialog to store the image on your local system.

  - **Save PTP** &ndash; Converts the image buffer to the `.ptp` binary image format and displays a standard file-save dialog to store the image on your local system.

  - **Extract** &ndash; Opens a temporary window and copies the contents of the image buffer to that window as ASCII text, similar to the `.ptx` image format. From that temporary window you can save the contents of the window to a file or copy/paste the data into another program. Most browsers will allow you to print the text using a menu item or the `Ctrl-P` keys or their equivalent. If you save the window, _make sure that you save as **text**_, not HTML. When you are finished, simply close the temporary window.

  - **Clear** &ndash; Clears the punch image buffer and closes the panel.

  - **Close** &ndash; Simply closes the panel.

See [Paper Tape Image Files](#paper-tape-image-files) below in the Appendix for details on these image file formats.

Saving or extracting the image buffer does not alter the contents of the buffer. Thus, you can save the buffer in multiple formats if desired. Each of the save dialogs provides a default file name with the appropriate extension, which you can change before saving. If your browser saves the file without opening a dialog, check your browser settings &ndash; there should be an option to select where downloads are to be saved.


# Appendix

## LGP-21 Tape Code

The LGP-21 used a 6-bit character code.  The Flexowriter used with the system was modified to accept and generate that code. The Flexowriter supported only 51 of the possible 64 codes, however, and two of those codes, Tape-Feed and Delete were ignored when read from paper tape and were not printed. The Flexowriter could not generate the other 13 codes and those codes were ignored when read from tape or received from the LGP-21. The optional Tally tape reader and punch devices supported all 64 codes, however.

The codes were punched on 1-inch wide, 8-level paper tape in the following format:

    _ _ 6 1 2.3 4 5

Where the `_` are unused channels on the tape and are ignored, and `.` represents the sprocket hold on the tape.

The `6` and `5` channels are termed "zones," and serve to distinguish among numeric, alphabetic, and special characters. There are no codes for upper- vs lower-case letters. Instead there are shift codes that change the way that most codes are interpreted.

The middle four channels (`1 2 3 4`) form a hexadecimal code. The LGP-21 could read and write either 4- or 6-bit code values. When reading and writing 4-bit values, the zone bits were stripped off during input and zones of `0 _ _ _ _ 1` supplied on output. Within the LGP-21 processor, the tape codes were rotated left one bit to the format `1 2 3 4 5 6`, which placed both zone bits at the end of the code and simplified the handling of codes for 4- and 6-bit Input and Print instructions.

The following table shows all of the LGP-21 tape codes with their character assignments, internal LGP-21 code, and the ASCII character assigned to them for use in the text-based `.ptx` tape-image files.

<table cellspacing="0" cellpadding="2" border="1">
  <caption>LGP-21 Tape Codes</caption>
  <tbody>
    <tr>
      <th>Upper<br>
        Case</th>
      <th>Lower<br>
        Case</th>
      <th>Tape Code<br>
        6 1234 5</th>
      <th>Internal Code<br>
        1234 56</th>
      <th>PTX Image<br>
        ASCII Char</th>
    </tr>
    <tr>
      <td>)</td>
      <td>0</td>
      <td>0 0000 1</td>
      <td>0000 10</td>
      <td><code>0</code></td>
    </tr>
    <tr>
      <td>L</td>
      <td>1</td>
      <td>0 0001 1</td>
      <td>0001 10</td>
      <td><code>1</code></td>
    </tr>
    <tr>
      <td>*</td>
      <td>2</td>
      <td>0 0010 1</td>
      <td>0010 10</td>
      <td><code>2</code></td>
    </tr>
    <tr>
      <td>"</td>
      <td>3</td>
      <td>0 0011 1</td>
      <td>0011 10</td>
      <td><code>3</code></td>
    </tr>
    <tr>
      <td>Δ</td>
      <td>4</td>
      <td>0 0100 1</td>
      <td>0100 10</td>
      <td><code>4</code></td>
    </tr>
    <tr>
      <td>%</td>
      <td>5</td>
      <td>0 0101 1</td>
      <td>0101 10</td>
      <td><code>5</code></td>
    </tr>
    <tr>
      <td>$</td>
      <td>6</td>
      <td>0 0110 1</td>
      <td>0110 10</td>
      <td><code>6</code></td>
    </tr>
    <tr>
      <td>π</td>
      <td>7</td>
      <td>0 0111 1</td>
      <td>0111 10</td>
      <td><code>7</code></td>
    </tr>
    <tr>
      <td>Σ</td>
      <td>8</td>
      <td>0 1000 1</td>
      <td>1000 10</td>
      <td><code>8</code></td>
    </tr>
    <tr>
      <td>(</td>
      <td>9</td>
      <td>0 1001 1</td>
      <td>1001 10</td>
      <td><code>9</code></td>
    </tr>
    <tr>
      <td>A</td>
      <td>a</td>
      <td>1 1110 0</td>
      <td>1110 01</td>
      <td><code>a</code></td>
    </tr>
    <tr>
      <td>B</td>
      <td>b</td>
      <td>1 0001 0</td>
      <td>0001 01</td>
      <td><code>b</code></td>
    </tr>
    <tr>
      <td>C</td>
      <td>c</td>
      <td>1 1101 0</td>
      <td>1101 01</td>
      <td><code>c</code></td>
    </tr>
    <tr>
      <td>D</td>
      <td>d</td>
      <td>1 0101 0</td>
      <td>0101 01</td>
      <td><code>d</code></td>
    </tr>
    <tr>
      <td>E</td>
      <td>e</td>
      <td>1 1001 0</td>
      <td>1001 01</td>
      <td><code>e</code></td>
    </tr>
    <tr>
      <td>F</td>
      <td>f</td>
      <td>0 1010 1</td>
      <td>1010 10</td>
      <td><code>f</code></td>
    </tr>
    <tr>
      <td>G</td>
      <td>g</td>
      <td>0 1011 1</td>
      <td>1011 10</td>
      <td><code>g</code></td>
    </tr>
    <tr>
      <td>H</td>
      <td>h</td>
      <td>1 1100 0</td>
      <td>1100 01</td>
      <td><code>h</code></td>
    </tr>
    <tr>
      <td>I</td>
      <td>i</td>
      <td>1 0100 0</td>
      <td>0100 01</td>
      <td><code>i</code></td>
    </tr>
    <tr>
      <td>J</td>
      <td>j</td>
      <td>0 1100 1</td>
      <td>1100 10</td>
      <td><code>j</code></td>
    </tr>
    <tr>
      <td>K</td>
      <td>k</td>
      <td>0 1101 1</td>
      <td>1100 10</td>
      <td><code>k</code></td>
    </tr>
    <tr>
      <td>M</td>
      <td>m</td>
      <td>1 0111 0</td>
      <td>0111 01</td>
      <td><code>m</code></td>
    </tr>
    <tr>
      <td>N</td>
      <td>n</td>
      <td>1 0110 0</td>
      <td>0110 01</td>
      <td><code>n</code></td>
    </tr>
    <tr>
      <td>O</td>
      <td>o</td>
      <td>1 1000 1</td>
      <td>1000 11</td>
      <td><code>o</code></td>
    </tr>
    <tr>
      <td>P</td>
      <td>p</td>
      <td>1 1000 0</td>
      <td>1000 01</td>
      <td><code>p</code></td>
    </tr>
    <tr>
      <td>Q</td>
      <td>q</td>
      <td>0 1110 1</td>
      <td>1110 10</td>
      <td><code>q</code></td>
    </tr>
    <tr>
      <td>R</td>
      <td>r</td>
      <td>1 0011 0</td>
      <td>0011 01</td>
      <td><code>r</code></td>
    </tr>
    <tr>
      <td>S</td>
      <td>s</td>
      <td>1 1111 0</td>
      <td>1111 01</td>
      <td><code>s</code></td>
    </tr>
    <tr>
      <td>T</td>
      <td>t</td>
      <td>1 1011 0</td>
      <td>1011 01</td>
      <td><code>t</code></td>
    </tr>
    <tr>
      <td>U</td>
      <td>u</td>
      <td>1 1010 0</td>
      <td>1010 01</td>
      <td><code>u</code></td>
    </tr>
    <tr>
      <td>V</td>
      <td>v</td>
      <td>1 0111 1</td>
      <td>0111 11</td>
      <td><code>v</code></td>
    </tr>
    <tr>
      <td>W</td>
      <td>w</td>
      <td>0 1111 1</td>
      <td>1111 10</td>
      <td><code>w</code></td>
    </tr>
    <tr>
      <td>X</td>
      <td>x</td>
      <td>1 1001 1</td>
      <td>1001 11</td>
      <td><code>x</code></td>
    </tr>
    <tr>
      <td>Y</td>
      <td>y</td>
      <td>1 0010 0</td>
      <td>0010 01</td>
      <td><code>y</code></td>
    </tr>
    <tr>
      <td>Z</td>
      <td>z</td>
      <td>1 0000 0</td>
      <td>0000 01</td>
      <td><code>z</code></td>
    </tr>
    <tr>
      <td colspan=2>Space</td>
      <td>1 0000 1</td>
      <td>0000 11</td>
      <td>(space)</td>
    </tr>
    <tr>
      <td>_</td>
      <td>-</td>
      <td>1 0001 1</td>
      <td>0001 11</td>
      <td><code>-</code></td>
    </tr>
    <tr>
      <td>=</td>
      <td>+</td>
      <td>1 0010 1</td>
      <td>0010 11</td>
      <td><code>+</code></td>
    </tr>
    <tr>
      <td>:</td>
      <td>;</td>
      <td>1 0011 1</td>
      <td>0011 11</td>
      <td><code>;</code></td>
    </tr>
    <tr>
      <td>?</td>
      <td>/</td>
      <td>1 0100 1</td>
      <td>0100 11</td>
      <td><code>/</code></td>
    </tr>
    <tr>
      <td>]</td>
      <td>.</td>
      <td>1 0101 1</td>
      <td>0101 11</td>
      <td><code>.</code></td>
    </tr>
    <tr>
      <td>[</td>
      <td>,</td>
      <td>1 0110 1</td>
      <td>0110 11</td>
      <td><code>,</code></td>
    </tr>
    <tr>
      <td colspan=2>Tape Feed</td>
      <td>0 0000 0</td>
      <td>0000 00*</td>
      <td><code>_</code></td>
    </tr>
    <tr>
      <td colspan=2>Lower Case</td>
      <td>0 0001 0</td>
      <td>0001 00*</td>
      <td><code>}</code></td>
    </tr>
    <tr>
      <td colspan=2>Upper Case</td>
      <td>0 0010 0</td>
      <td>0010 00*</td>
      <td><code>{</code></td>
    </tr>
    <tr>
      <td colspan=2>Color-Shift</td>
      <td>0 0011 0</td>
      <td>0011 00*</td>
      <td><code>^</code></td>
    </tr>
    <tr>
      <td colspan=2>Carriage-Return</td>
      <td>0 0100 0</td>
      <td>0100 00*</td>
      <td><code>&lt;</code></td>
    </tr>
    <tr>
      <td colspan=2>Backspace</td>
      <td>0 0101 0</td>
      <td>0101 00*</td>
      <td><code>!</code></td>
    </tr>
    <tr>
      <td colspan=2>Tab</td>
      <td>0 0110 0</td>
      <td>0110 00*</td>
      <td><code>|</code></td>
    </tr>
    <tr>
      <td colspan=2>Conditional-Stop</td>
      <td>0 1000 0</td>
      <td>n/a</td>
      <td><code>'</code></td>
    </tr>
    <tr>
      <td colspan=2>Delete</td>
      <td>1111 11</td>
      <td>n/a</td>
      <td><code>~</code></td>
    </tr>
    <tr>
      <td colspan=2>(unassigned)</td>
      <td>0 0111 0</td>
      <td>0111 00*</td>
      <td><code>"</code></td>
    </tr>
    <tr>
      <td colspan=2>(unassigned)</td>
      <td>0 1001 0</td>
      <td>1001 00*</td>
      <td><code>$</code></td>
    </tr>
    <tr>
      <td colspan=2>(unassigned)</td>
      <td>0 1010 0</td>
      <td>1010 00*</td>
      <td><code>%</code></td>
    </tr>
    <tr>
      <td colspan=2>(unassigned)</td>
      <td>0 1011 0</td>
      <td>1011 00*</td>
      <td><code>&amp;</code></td>
    </tr>
    <tr>
      <td colspan=2>(unassigned)</td>
      <td>0 1100 0</td>
      <td>1100 00*</td>
      <td><code>(</code></td>
    </tr>
    <tr>
      <td colspan=2>(unassigned)</td>
      <td>0 1101 0</td>
      <td>1101 00*</td>
      <td><code>)</code></td>
    </tr>
    <tr>
      <td colspan=2>(unassigned)</td>
      <td>0 1110 0</td>
      <td>1110 00*</td>
      <td><code>*</code></td>
    </tr>
    <tr>
      <td colspan=2>(unassigned)</td>
      <td>0 1111 0</td>
      <td>1111 00*</td>
      <td><code>:</code></td>
    </tr>
    <tr>
      <td colspan=2>(unassigned)</td>
      <td>1 1010 1</td>
      <td>1010 11</td>
      <td><code>=</code></td>
    </tr>
    <tr>
      <td colspan=2>(unassigned)</td>
      <td>1 1011 1</td>
      <td>1011 11</td>
      <td><code>&gt;</code></td>
    </tr>
    <tr>
      <td colspan=2>(unassigned)</td>
      <td>1 1100 1</td>
      <td>1100 11</td>
      <td><code>?</code></td>
    </tr>
    <tr>
      <td colspan=2>(unassigned)</td>
      <td>1 1101 1</td>
      <td>1101 11</td>
      <td><code>@</code></td>
    </tr>
    <tr>
      <td colspan=2>(unassigned)</td>
      <td>1 1110 1</td>
      <td>1110 11</td>
      <td><code>`</code></td>
    </tr>
  </tbody>
</table>

Codes marked with an asterisk (*) are only recognized by the LGP-21 when input in 6-bit mode.

Note how the decimal digits have zones of the form `0 _ _ _ _ 1` and that the codes for the letters `f`, `g`, `j`, `k`,`q`, and `w` also have the same zones. Also note that the middle four bits of the codes for those letters are `1010`, `1011`, `1100`, `1101`, `1110`, and `1111`, respectively. That is why the LGP21 uses `fgjkqw` instead of `abcdef` for hexadecimal. Reading those letters in 4-bit mode yields the binary values for 10-15. That is also why instruction codes and other hexadecimal data can be entered using other characters whose middle four bits also yield the desired hexadecimal value, e.g., `u` instead of `f` or `i` instead of `4`.


## Paper-Tape Image Files

The retro-lgp21 emulator supports two paper-tape image file formats.


### PTP Format (.ptp)

PTP images are a binary byte stream. Each tape frame is represented by one byte with the 6-level tape code in the low-order six bits of the byte, thus:

    _ _ 6 1 2.3 4 5

where the "_" represent high-order bits in the byte that are ignored and should be zero and "." is the location of the sprocket hole.


### PTX Format (.ptx)

PTX images are ordinary ASCII text files. The characters in the "PTX Image ASCII Char" column of the [LGP-21 Tape Code](#lgp-21-tape-code) table above are the ASCII codes used when converting the punch image buffer to `.ptx` format. That conversion outputs letters in lower case, but the reader recognizes all ASCII letter codes in a case-insensitive manner. The case in which the tape codes are printed is determined by the presence and position of Upper- and Lower-Case shift codes in the text. Other emulators and conversion utilities should treat PTX files as case-insensitive as well.

To allow identification and descriptive information to be included in the file, comments may be included by prefixing them with a `#` character. A comment may start at any point in the file, including in the middle of data and control digits. The comment is terminated by the next ASCII carriage return (hex 0D) or line feed (hex 0A) encountered.

Other than terminating comments, carriage-return and line-feed characters have no significance in a .ptx image file and must be ignored by an entity reading the image file. To read a carriage-return code into the LGP-21 or cause a carriage-return on the Flexowriter, you must use an LGP-21 Carriage-Return tape code, `0 0100 0`, which is represented as `<` in a .ptx image file.

Any comments, or any characters in the file other than those specified above, including new-lines and tabs, are simply discarded by the reader when the file is loaded and do not affect the speed with which the reader will read the data. When saving the image buffer as .ptx, the punch will format an ASCII new-line sequence after each LGP-21 Carriage-Return code, which will then be ignored by the reader on input. This is done to enhance the readability of the resulting text file. The new-line sequence can be any of carriage-return/line-feed (hex 0D0A), line-feed only (hex 0A), or carriage-return only (hex 0D).


## Type-O-Matic Mode

> _**NOTE** &ndash; **This feature is currently experimental and may not function properly in all cases.**_

The Flexowriter is the primary means for input of instructions and data into the LGP-21. As useful as that was in the 1960s and '60s, it is not particularly easy or quick to use, especially since there was no way to correct mistakes without starting over on what you were entering. Therefore, it would be nice to be able to prepare some of this input off line using a modern editor and then effectively "paste" it into the Flexowriter.

The Flexowriter has a feature called **Type-O-Matic** that supports this concept. It allows you to prepare text representing a sequence of keystrokes using your favorite text editor and then literally copy/paste that sequence into the Flexowriter frame. That sequence will then be "played" by the Flexowriter as if you had entered those keystrokes directly. The playback occurs at the Flexowriter's normal speed.

The Type-O-Matic is best used for short sequences of text such as entering the words for an initial bootstrap sequence.

Typically you would enter the text into a standard text editor and copy/paste it into the Flexowriter from there. You can of course save the text in a file and open it again later for modification or to copy/paste it into the LGP-21. At present, the Type-O-Matic supports only copy/paste &ndash; it will not read a text file directly.

The Type-O-Matic feature works as follows:

  - Select and copy to the clipboard the text you want to paste. See below for details on preparing the text.
  - Paste that text into the emulator's window containing the Flexowriter frame. In order for this to work, that window must have "the focus." You may need to click somewhere in the window first to set the focus there. Pasting by means of `Ctrl-V`  and the window menu will work, but neither Chrome nor Firefox under Windows support paste using their right-click context menus.
  - A small panel will appear in the upper-right of the paper area with a progress bar and a couple of buttons. Multiple pastes will append to any existing text in the Type-O-Matic buffer.
  - If an LGP-21 Input instruction is currently executing, the pasted text will be submitted automatically, one character at a time, as if it had been typed on the keyboard. The progress bar will move from right to left as the keystrokes are submitted from the paste buffer, indicating the proportional amount of buffered text remaining.
  - If an Input instruction is not currently executing, the pasted text will simply be printed.
  -  The panel will close once the buffer is empty.

The Type-O-Matic panel that pops up on top of the paper area looks like this:

![LGP-21 Typewriter Type-O-Matic Panel](images/Type-O-Matic-Panel.png)

When an Input instruction terminates, either by a Conditional-Stop (`'`) code or because the <span style="white-space:nowrap">I/O</span> was canceled, any Type-O-Matic keystroke submission that is in progress will stop. It will resume automatically when the next Input instruction is executed.

Typing on the Flexowriter keyboard while Type-O-Matic submission is in progress should be avoided.

You can temporarily suspend automated keystroke submission at any time. To do so, click the **Pause** button on the Type-O-Matic panel. The button label will change to **Resume**. You can type normally while the pause is in effect. Clicking the button again will resume automated submission. Clicking the **Clear** button on the panel will empty the buffer of pasted text, terminate Type-O-Matic mode, and close the panel.

The text you paste into the Flexowriter's frame should consist only of valid Flexowriter characters as discussed in the [Appendix](#lgp-21-tape-code), plus the following special keystroke codes:

  - `'` represents a Conditional-Stop code to terminate input to the LGP-21.
  - `!` represents a Backspace keystroke. This will backspace the current printing position and generate a Backspace tape code. It is not a means of correcting mistakes.
  - `|` represents a Tab keystroke.
  - `<` represents a Carriage Return keystroke.
  - `^` represents a color-shift keystroke.

As with input from the keyboard, Type-O-Matic mode will automatically generate the necessary Upper- and Lower-Case shift codes to represent the shift-case of the characters that you type.

Spaces may be included in the pasted text and will generate Space tape codes. ASCII new-line characters are discarded and _not_ interpreted as a Carriage-Return code. All other non-Flexowriter characters are considered invalid, are discarded, and will cause a momentary cursor flash, just as they would if keying them in directly from the keyboard.

Comments may be included in the pasted text. A comment begins with a `#` and terminates with the next new-line &ndash; the same convention as for `.ptx` paper-tape image files. Comments are discarded when the paste takes place and are not stored in the paste buffer.

Note that the Type-O-Matic feature is intended simply to be a convenient way to enter sequences of keystrokes reliably and repeatedly. It is not intended to be any kind of comprehensive scripting facility for automated operation of the retro-lgp21 emulator.
