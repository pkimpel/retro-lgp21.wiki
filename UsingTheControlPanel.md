# Using the Control Panel

The General Precision LGP-21 had a small Control Panel on the top of the cabinet that held the memory disk and processor logic. In the retro-lgp21 emulator, the Control Panel looks like this:

![LGP-21 Control Panel](images/lgp21-Control-Panel-Window.png)

The circular display was an optional device in a separate housing, but in the emulator is shown next to the Control Panel. This display shows the current values of the C register (program counter), the R register (current instruction register, labeled **I** on the 'scope), and the A register (accumulator) as square waves. When a bit in a register is 1, the green display trace is high; when a bit is 0, the trace is low. The display was a standard oscilloscope tube. A black reticule immediately in front of the tube had markings and legends that identified the bit locations and sub-fields in the register words.

The Control Panel itself is in two sections, a gray frame on top with set of switches and buttons, and a white frame below with four square indicator lamps. Some of the lamps are also push buttons.


### The Gray Frame

The top section of the Control Panel has switches and buttons the operator can use to control the operation of the system and to some degree the programs running in it.

**BS-4**, **BS-8**, **BS-16**, **BS-32**, and **TC** are toggle switches that can be sensed by programs as they run. You can click those switches to toggle their settings, but their position only matters when a program examines their state. You can also click the on/off captions to the left of any of the switches to set their position. See the the <span style="white-space:nowrap">`-T`</span> (Transfer Control) and `Z` (Sense) instructions in the [LGP-21 Programming Manual](https://bitsavers.org/pdf/generalPrecision/LGP-21/LGP-21_Programming_Manual_1963.pdf) (pages 2-6 and 2-8) for information on how these switches are sensed by software.

**MODE** is the most important switch and is the one used most frequently. It has three positions:

- **MAN INPUT** is used in bootstrapping a program into memory. Putting the switch in this position clears the C register to zero and initiates an Input instruction to do a 4-bit read from the Flexowriter. This mode allows one word to be entered in hexadecimal from the Flexowriter (either keyboard or paper tape) and loaded into the A register. See the discussion below [on bootstrapping](#bootstrapping-the-system) for more information.

- **ONE OPER** is used to halt the system and do single stepping. Moving to this position from **MAN INPUT** cancels the Input instruction and puts the Processor in a halted state. Moving to this position from **NORMAL** halts the Processor at the end of the current instruction. With the switch in this position, pressing the **START** lamp in the white frame will cause the Processor to single-step by executing its next instruction and then halting.

- **NORMAL** is used to allow the Processor to run continuously. When moving from **ONE OPER** to this position, the Processor remains halted until you click the **START** lamp, at which point the Processor begins executing instructions from memory until an instruction halts it or you move the switch to **ONE OPER** or **MAN INPUT**.

Clicking the **MODE** switch will cycle it up and down through its three positions. It is often easier to click one of the captions on the left of the switch to set it directly to the desired position.

On the right of the **MODE** switch are two buttons, **EXECUTE** and **FILL CLEAR**, which are used with the **MODE** switch during bootstrapping and are discussed further in [that section](#bootstrapping-the-system) below.

The positions of all of the switches on the gray frame are preserved across emulator shutdowns and restarts.

Below the **TC** switch is a run timer. It counts in increments of 0.1 seconds when the Processor is running and pauses when the Processor is halted. It also pauses when the main window is hidden and emulation is suspended. You can reset the timer to zero at any time by double-clicking it.

This timer was not present on a real LGP-21 but is provided in the emulator as a convenience for timing programs while they run.


### The White Frame

The white frame has four square lamps:

- **POWER** &ndash; This white lamp lights when the emulator is loaded and ready to use. The emulator automatically "powers on" when it is loaded. _DOUBLE click_ the lamp to shut down the emulator gracefully. The processor will be halted if it is running and any active <span style="white-space:nowrap">I/O</span> operation will be canceled. The lamp will grow dim over the next couple of seconds and then the window overlay containing the Control Panel and Flexowriter windows will close, revealing the Home Page underneath. At that point you can use the Home page window for other purposes, including moving to a different web page.

- **I/O** &ndash; This white lamp lights when an <span style="white-space:nowrap">I/O</span> instruction (Input or Print) is executing in the Processor. It also lights when you set the **MODE** switch to **MAN INPUT**, because that setting causes the Processor to be put into a state similar to that of an Input instruction addressing the Flexowriter. When the lamp is lit, clicking it will cancel the <span style="white-space:nowrap">I/O</span> in progress, _except_ when the **MODE** switch is in **MAN INPUT**. That <span style="white-space:nowrap">I/O</span> state cannot be canceled and persists until you switch out of **MAN INPUT**. Clicking this lamp will also clear the A register and leave the Processor in a halted state.

- **STOP** &ndash; This red lamp lights when the Processor is halted. <!-- It may blink off briefly when pressing keys on the Flexowriter keyboard during an Input instruction because the Processor runs briefly to store the keystroke's internal code in the accumulator. --> The **STOP** and **START** lamps are complementary &ndash; whenever one is on, the other will be off.

- **START** &ndash; This white lamp lights when the Processor is running. Clicking the lamp when the **MODE** switch is in the **NORMAL** position will start the Processor running continuously. Clicking the lamp when the **MODE** switch is in the **ONE OPER** position will single-step the Processor for the next instruction only. The lamp will be off and inoperative when the switch is in the **MAN INPUT** position. Clicking the lamp when it is lit and the Processor is already running has no effect.

The blue number in the lower-right corner of this section of the Control Panel indicates the version of the retro-lgp21 emulator you are running. DOUBLE-clicking this number enables an instruction-by-instruction trace to the browser's JavaScript Console. See the [Using the Diagnostic Features](UsingTheDiagnosticFeatures#diagnostic-trace) wiki page for details.


### Diagnostic Panel

The retro-lgp21 emulator supports a few non-obvious diagnostic features. These were originally developed to aid in debugging the emulator, but they may also be useful for debugging LGP-21 programs and tracing program execution to understand what the program is doing. DOUBLE-clicking the turquoise **GP** logo in the upper-left of the Control Panel will open a pop-up Diagnostic Panel that looks like this:

![retro-lgp21 Diagnostic Panel](images/lgp21-Diagnostic-Panel.png)

This panel allows you to:

  * Generate a hexadecimal dump of the memory disk.
  * Enable the display of run-time performance statistics.
  * Save a complete memory image to a file and restore it later on the same or a different instance of the emulator.

For more information on this panel, see the [[Using the Diagnostic Features|UsingTheDiagnosticFeatures]] wiki page.

The remaining Control Panel features are discussed in the sub-sections below.


## Bootstrapping the System

_Bootstrapping_, as in "pulling yourself up by your bootstraps," refers to the process of initializing the processor and memory so that it will load a program into memory and begin executing it.

Since the memory for the LGP-21 was on a magnetic disk platter, its contents were preserved during the time the system was powered off. The emulator duplicates this behavior by saving the contents of memory when the emulator is shut down and restoring those contents the next time the emulator is powered back up. This save-and-restore mechanism is automatic and takes place silently.

The memory data is stored in a private location inside your browser profile folder. If you are using multiple browsers on your workstation, or loading the emulator from multiple locations, the saved memory data is subject to the browser's [same-origin policy](https://en.wikipedia.org/wiki/Same-origin_policy), meaning that separate copies of the data are maintained for each combination of the URL scheme (http/https), host name, and port number from which the browser is loaded. Thus, each unique browser/origin combination will maintain a separate copy of the memory data.

Therefore, because the memory is persistent, it may not be necessary to perform a full bootstrap operation each time the emulator is powered on. It was commonplace to leave a utility loader program at certain locations in memory and use that for loading programs. As long as that utility is not overwritten by other programs or data, it will remain in memory across emulator shutdowns. Thus, the bootstrapping process reduces to manually entering only one instruction to branch to the entry point of that program.

Note that this memory persistence is not limited just to a loader utility. Any and all programs that are present in the memory when the emulator is shut down will still be present when it is powered back up again. The method of restarting such programs varies from program to program, however, and the user must know those details and activate them manually.


### The Program Input Routine

The most commonly-used loader was **PIR**, the **P**rogram **I**nput **R**outine. A binary image of the paper tape for the version used with the Flexowriter is available from the [retro-lgp21 repository](https://github.com/pkimpel/retro-lgp21/blob/main/software/utilities/Program_Input_Routine_v2_Flexowriter.ptp) and additional images in other formats and for other input devices are available from Rhys Weatherly's [lgp21-tools repository](https://github.com/rweather/lgp21-tools/tree/main/tapes).

Alas, documentation for PIR in English apparently is lost. The version of PIR used with the LGP-30 was similar to that for the LGP-21, however, and the [instructions for that version](https://bitsavers.org/pdf/generalPrecision/LGP-30/LGP-30_Subroutine_Manual_Oct60.pdf) (starting on PDF page 9) seem work with the LGP-21 version. A version of the LGP-21 PIR documentation [in German](https://github.com/technikum29/LGP-21/blob/main/manuals/LGP-21%20Unterprogramm-Handbuch.pdf) does exist, however, starting in that document on PDF pages 74 and 84.

#### The Hard Way to Load PIR

Once you have a copy of the PIR tape image, loading it to the memory disk involves using a tedious bootstrap procedure described in the [LGP-21 Reference Manual](https://bitsavers.org/pdf/generalPrecision/LGP-21/LGP-21_Reference_Manual_1963.pdf), starting on page 27. The tape image then takes a few minutes to load from the Flexowriter tape reader. Thus it is advantageous to avoid this process each time by leaving PIR undisturbed in memory.

#### The Easy Way to Load PIR

To avoid going through that PIR bootstrapping procedure, you can use the emulator's [Load Memory](https://github.com/pkimpel/retro-lgp21/wiki/UsingTheDiagnosticFeatures#load-memory) feature to load a memory image containing a ready-to-run copy of PIRv2. To do that, perform the following steps. Note that this procedure will completely replace the contents of your emulator instance's memory disk.
  1. Download the memory image (a JSON text file) from the project's [GitHub repository](https://github.com/pkimpel/retro-lgp21/blob/main/software/utilities/retro-lgp21-PIRv2-Memory-Load.json).
  1. Start the emulator if it is not already started.
  1. In the upper-left corner of the Control Panel, double-click the turquoise "GP" logo to open the Diagnostic Panel.
  1. Click the **Load Memory** button on that panel.
  1. In the dialog that opens, use the file picker to select the memory-image JSON file you downloaded.
  1. On the pop-up alert that appears, confirm that you want to completely replace the contents of your memory disk.
  1. Close the Diagnostic Panel. PIR is now on your memory disk and will remain there until you overwrite it with something else.
  1. Then use the following procedure to load a PIR-compatible program tape image using that copy of PIR.

#### Running PIR Once it is Loaded

PIR occupies logical tracks 0-2 (addresses 0 to 191) and part of logical track 63 (addresses 4032 to 4095) on the memory disk. The entry point to PIR is at address 0, so if PIR is already loaded to the disk, you can run it to load a PIR-compatible tape image with the following procedure:
  1. Halt the LGP-21 if it is not already halted by setting the **MODE** switch on the Control Panel to **ONE OPER**.
  1. On the Flexowriter, click the "3-bar" icon on the left to open the tape reader menu. Then click the **UNLOAD** button in the menu to make sure the reader's internal buffer is empty.
  1. Still in the tape reader menu, click the file-picker button to select the desired tape image file from your workstation and load it into the reader's buffer. The menu closes automatically after two seconds.
  1. Set the **MODE** switch to the **MAN INPUT** position. The **<span style="white-space:nowrap">I/O</span>** lamp should light.
  1. On your workstation keyboard, type `000u0000`, which is an Unconditional Transfer (branch) instruction to location zero. Typing a `'` for the conditional stop code that normally terminates a word of input is optional in this case. What you typed will enter the A register on the 'scope. If you make a mistake, just type enough zeroes to shift what you had typed out of the A register and then start over typing the instruction word.
  1. Click the **FILL CLEAR** button. This will transfer the instruction in A to the R register (labeled as **I** on the 'scope).
  1. Move the **MODE** switch to the **ONE OPER** position. The **<span style="white-space:nowrap">I/O</span>** lamp will go out.
  1. Press the **EXECUTE** button. The Processor will execute the instruction you just placed in the R register and then halt.
  1. Make sure that the **MAN INPUT** lever on the Flexowriter is in its _up_ position. _The **MAN INPUT** switch must be **up** in order to load from paper tape_.
  1. Move the **MODE** switch on the Control Panel to the **NORMAL** position.
  1. Click the **START** lamp on the Control Panel. The **START** lamp should light, followed quickly by the **<span style="white-space:nowrap">I/O</span>** lamp. The reader should start reading the tape, and the data being loaded will echo on the Flexowriter's paper area. The load should continue automatically from that point.

When using PIR, the **BS-32** switch on the gray frame of the Control Panel determines whether PIR will halt when the load completes or start the loaded program. If the switch is off (down), PIR halts; if the switch is on (up), it starts the program immediately after the load completes. The position of the switch matters only at the time the load completes.