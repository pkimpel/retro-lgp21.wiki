# Using the Diagnostic Features

This page describes a number of utility emulator features intended primarily for software diagnostics and debugging.

## Diagnostic Panel

At the top-left of the Control Panel is a turquoise GP logo. Double-clicking this logo will open the emulator's Diagnostic Panel over the Control Panel.

![retro-lgp21 Diagnostic Panel](images/lgp21-Diagnostic-Panel.png)

This panel is a retro-lgp21 emulator-specific addition. It is intended primarily as a monitoring and debugging aid for the emulator itself, but some of its elements can be useful to view during normal operations for debugging or monitoring program execution.

You can open, close, and re-open the Diagnostic Panel as often as desired. Clicking the **Close Panel** button closes the Diagnostic Panel. The remaining panel features are discussed in the following sections.

Some of the diagnostic features display LGP-21 addresses in "track/sector decimal" or TTSS format. "TT" is the first six bits of the address (the track number) in decimal (0-63). "SS" is the last six bits of the address (the sector number) in decimal (0-63). This notation is used by the LGP-21 documentation and commonly in machine-language coding.


## Memory Dump

Clicking the **Memory Dump** button will open a temporary window on your workstation and display a complete hexadecimal dump of the LGP-21's disk memory plus the major Processor registers. The Diagnostic Panel will close automatically after the dump is generated.

From that temporary window you can save the contents of the window to a file or copy/paste the data into another program. Most browsers will allow you to print the text using a menu item or the `Ctrl-P` keys or their equivalent. If you save the window, _make sure that you save as **text**_, not HTML. When you are finished with the dump, simply close the temporary window.

The first portion of a dump looks like the following. For a sample of a complete Memory Dump, see [this page](images/retro-lgp21-Memory-Dump-Sample.txt). You may wish to open this link in a separate window or tab.

![retro-lgp21 Memory Dump Snippet](images/lgp21-Memory-Dump-Snippet.png)

Unless noted otherwise, all hexadecimal values in the dump are formatted as `ABCDEF` hex instead of the LGP-21's native convention of `fgjkqw` hex, because most people have a better intuitive grasp of what `ABCDEF` hex represents.

The first line of the dump contains the version of the emulator and the date and time the dump was taken.

The next four lines show the major registers and flip-flops in the system:

  - **C** is the program counter in hex, followed by the next instruction address field from that register in LGP-21 "track/sector decimal" (TTSS) format, followed by the address in plain decimal. If the high-order bit of the C register is set, then an arithmetic overflow condition has occurred and not yet been reset.

  - **R** is the current instruction word in hex, followed by a disassembly of the instruction's op code mnemonic letter and operand address in TTSS decimal, followed by the operand address in parentheses as plain decimal.

  - **A** is the current accumulator value in hex, followed by the word's decimal representation, followed by the value expressed using [LGP-21 ASCII tape code](UsingTheFlexowriter#lgp-21-tape-code).

  - **P** is a 6-bit register used for various purposes in the Processor. It is shown in hex and within parentheses as binary. Following that is the 4-bit **Q** register formatted as individual flip-flops, with `+` indicating the flip-flop is set (1) and `-` indicating the flip-flop is reset (0).

Following that are the words from memory, formatted eight words per line in hexadecimal. On the left of each line is the address of the first word on the line, formatted in three different ways:
  1. Plain decimal (i.e., addresses 0-4095).
  1. LGP-21 "track/sector decimal" (TTSS).
  1. Formatted in `fgjkqw` hexadecimal the way it appears in last four hex digits of the C register or an instruction word. This is simply the address shifted left by two bits (i.e., multiplied by four) and translated to hexadecimal.

To the right of the eight hex words on a line are the same words formatted using [LGP-21 ASCII tape code](UsingTheFlexowriter#lgp-21-tape-code).

The dump does a simple form of compression. At the start of each line, it examines the next words of memory for contiguous runs of the same word value. If there is more than one complete line of such words, all of those duplicate words are elided and replaced by a line similar to this:

    [ 1080 words of 00000000 "_____" ]

which shows the number of words elided and their value in both hexadecimal and LGP-21 tape code. This compression will always start and end on a modulo-8 address and elide a multiple of eight words.


## Timing Statistics

Below the Memory Dump button on the Diagnostic panel is a check box labeled **Show Timing Statistics**. Ticking this check box enables a display of run-time performance statistics at the top of the Control Panel's white frame. This data is updated in real time as the Processor executes instructions. The overhead for collecting and displaying these statistics is negligible.

The statistics output looks like this:

![retro-lgp21 Timing Statistics](images/lgp21-Emulator-Timing-Stats.png)

**Instr:** &ndash; The total number of instructions executed since the emulator was "powered on," followed by the average rate in instructions per second (yes, the LGP-21 really is that slow). This average will vary with the mix of instructions being executed, e.g., a Multiply can take 16 up to times longer than a Bring or an Add.

**Busy:** &ndash; the average percentage of real-world elapsed time that the emulated Processor is busy while executing instructions. This is a measure of how intensively the emulator is using the CPU in your workstation. Note that this does not include the time the browser spends in overhead functions, e.g., display rendering and garbage collection.

**Delay** &ndash; the average amount of elapsed real-world time the emulator is spending doing throttling delay, in milliseconds. The emulator attempts to run at the speed of a real LGP-21, but the emulation generally runs much faster than that, so the emulator throttles its performance by periodically suspending itself to allow real-world time to catch up.

At present, the throttling time-slice is 12ms, so the emulator will run a full speed until it has accumulated approximately 12ms of _emulated time_, then check how much real-world time has elapsed and delay for the difference between emulated and real-world time. The **Delay** statistic is simply a running average of that throttling delay time. If this average becomes small or goes negative, it means the emulator is having trouble staying ahead of real-world time.

**&#x0394;** &ndash; The average deviation between requested throttling delays and the actual delays that occurred, in milliseconds. The JavaScript running in a web page can request the browser to execute a function after a specified amount of time. This is how the throttling delay is accomplished.

The browser usually cannot execute that scheduled function exactly when requested, however, because the JavaScript in a web page can only be doing one thing at a time (i.e., multiple functions can run together asynchronously but not concurrently). Thus, other functions scheduled by JavaScript in the web page, or browser overhead functions like garbage collection, may need to finish first, or the browser may be competing with other programs running in your workstation for its CPU.

The **&#x0394;** deviation is simply the average of the difference between the amount of throttling delay that was requested and the delay that actually occurred. Lower values indicate the browser has plenty of idle-time "headroom" in which to run the emulator; values near or above the throttling time slice (12ms at present) indicate the browser is having trouble running the emulation faster than real world time. There is usually an inverse relationship between **Delay** and **&#x0394;**.

All averages in these statistics are computed using a running exponential average algorithm. The running exponential average is computed as:

(New Average) = (Old average)&times;(1 - &#x03b1;) + (New sample)*&#x03b1;.

The factor **&#x03b1;** ranges between 0 and 1 and determines the degree to which new samples affect the running average &ndash; larger values produce a running average over a shorter term; smaller values produce a running average over a longer-term. The &#x03b1; used in these statistics is `0.001`.


## Save Memory

Clicking the **Save Memory** button on the Diagnostic Panel will generate a complete copy of the LGP-21 disk memory and its major registers as a [JSON file](https://www.json.org/json-en.html). JSON files are a form of text file. This file can be generated only when the emulated Processor is in a stopped state.

When you click the button, the browser will display a standard file-save dialog so that you can store the file on your local workstation. The emulator will offer a default file name, which you can change before saving. It is best to save the file with a `.json` extension.

This feature is useful for archiving the state of the system in a text file for later inspection, reloading it to your emulator instance later, or transferring the current state of your emulator instance to some other emulator instance. For example, if you have spent the time loading one or more program tapes to the memory, you can save that memory image and quickly reload it later without having to go through the time and trouble of loading those tapes again.

There is no reason that other emulators or software cannot generate and use this memory-image format. The structure of the JSON file that is generated by retro-lgp21 is described in the next section.


## Load Memory

Clicking the **Load Memory** button on the Diagnostic Panel will reverse the process of the **Save Memory** button and reload a previously-created JSON file to the emulator's memory disk. This can be used to reload a previously archived memory image from your emulator or from another emulator instance.

When you click the button, the browser will display a standard file-open dialog from which you can select a JSON-format file. Only files with either a `.json` file name extension or the `application/json` MIME type are accepted. The emulator will do some basic validation to determine that the JSON file does indeed represent a retro-lgp21 memory image. It will then ask you to confirm that you want to completely replace the contents of your memory disk with the contents of the JSON file's image. The load should take less than a second.

The structure of a memory-image JSON file looks like this:
```
{
  "Comment": [
    "retro-lgp21 v0.14 State Dump - Sun May 24 2026 08:40:21 GMT-0700 (Pacific Daylight Time)"
  ],
  "Registers": {
    "C": 5548,
    "R": 660908,
    "A": 660908
  },
  "Memory": [
    656072,
    0,
    2147746304,
    851988,

    ...

    0,
    0
  ]
}
```

This example has been formatted to show its structure. The file generated by the emulator is output as one long string without new-lines or other white space. This compact and efficient to store and load, but difficult to read by eye. If you prefer to view the JSON text in its structured form, there are a number of free JSON formatters and editors available on the web, e.g., [this](https://jsonformatter.curiousconcept.com/) and [this](https://jsonformatter.org/).

A valid retro-lgp21 memory-image JSON file has a single JSON object (`{`...`}`) containing one or more first-level elements, each of which can be any valid JSON element type.

The only required element is `"Memory":`, which must be a JSON array (`[`...`]`) of decimal numbers. Each number is the value of one word of memory, starting with address 0. The contents of this array will be loaded to the memory disk of your emulator. Each number value will be converted to a 32-bit signed twos-complement integer before it is stored. If there are more than 4096 numbers in the array, those beyond address 4095 are ignored. If there are fewer than 4096 numbers in the array, they will be loaded into memory starting at address 0 and zeroes will be loaded into the remaining words.

The `"Comment":` element, if present, is ignored. It is intended to be an array of strings containing information about the image, but can be any type of JSON element. When the **Save Memory** button is clicked, the emulator always generates a comment entry in the resulting JSON file of the form shown above.

If the `"Registers":` element is present, it must be a JSON object (`{`...`}`). If that object contains any elements named `"C"`, `"R"`, or `"A"`, their values must be decimal numbers. Those numbers will be converted to 32-bit signed twos-complement integers and stored in the emulator's C, R, and A registers, respectively. Any registers not included in the object will be set to zero.

If the `"Registers":` element is not present, the existing register values in the emulator are not altered.

All other first-level elements in the global JSON object are simply ignored by the load.

The `"Registers":` element allows a JSON memory image to capture the complete execution state of the emulator and restore it later in the same or a different emulator instance. This means that after loading the image to your emulator instance, you could just place the **MODE** switch on the Control Panel to **NORMAL** and press the **START** button. The Processor will then fetch the instruction word at the address in the restored C register and begin executing whatever is in memory starting at that address.

For example, if you have a very long-running program and don't want to tie up your workstation with the emulator running for that period of time, you can halt the program at any point by setting the **MODE** switch on the Control Panel to **ONE OPER**, then open the Diagnostic Panel and save the current memory and register state to a JSON file. After that, you can use the emulator for another purpose and perhaps shut it down. Later, you can reload memory from the saved JSON file. Since the register values will be restored, you can then simply set **MODE** to **NORMAL** and click the **START** lamp on the Control Panel to resume executing the long-running program. This technique is termed a "checkpoint/restart."


## Diagnostic Trace

The emulator can generate a trace of instruction activity as a program executes. This facility is not controlled from the Diagnostic Panel, however. Instead, double-clicking the blue emulator version number in the lower-right corner of the Control Panel white frame toggles whether the trace is enabled. The version number will display as white text on a red background when the trace is enabled. The trace is disabled by default when the emulator is "powered on."

The trace is written to the JavaScript Console log, which in most browsers is part of the Developer Tools facility. In Google Chrome and Firefox, you access it by pressing F12, then select the Console tab in the Developer Tools window. If Tools displays as a panel in your main browser window, you may want to undock the panel as a separate window.

When the trace is enabled, the emulator will write one line to the console with a column heading for the trace fields. As instructions execute, trace lines for each instruction will be written to the JavaScript Console. The trace output looks like this:

![retro-lgp21-Diagnostic Trace Sample](images/lgp21-Diagnostic-Trace-Sample.png)

Most browsers have an option to timestamp each line in the console log as shown in the left-most column of this example. This timestamp can be useful to understand when things are happening in real time. Many browsers also include the name of the script and line number that generated the console line. This is generally not of much use when working with trace data.

A trace line for an instruction is always written at the completion of the instruction, just before starting the next instruction. When single-stepping execution, the trace is written at the end of each step.

Most browsers have a limit on how many lines are retained by their JavaScript Console. That limit is typically on the order of 10,000 lines. When that limit is exceeded, the oldest lines are silently discarded.

A trace line has the following column headings and values, aside from any browser-supplied timestamp and script file location columns.

**Phase** &ndash; indicates the instruction phase in which the trace was generated. The end of an instruction occurs in Phase 1 (P1) of the next instruction, but you may see P0 instead if this was the last instruction before the processor halts.

**Desc** &ndash; is a brief description of the type of trace line.
  - `End Op` is the most common and is written immediately after an instruction completes.
  - `Operand` is written, usually in P4, as the operand word for an instruction is fetched from memory. It shows the value of the operand word in the **Accumulator/Operand** column.
  - `R Result` is the result of an R (Store Return) instruction. The **Accumulator/Operand** field shows the value of the operand word after it has been modified with a return address by the instruction.
  - `Y Result` is similar to `R Result` but shows the result of a Y (Store Address) instruction.
  - `Store C` is the result of a C (Store and Clear) instruction. The `Accumulator/Operand` field shows the value of the accumulator before it is stored at the operand address and cleared to zero.
  - `Store H` is similar to `Store C` but for an H (Store and Hold) instruction. This instruction does not clear the accumulator as part of the store.

**WordTime** &ndash; is the disk word-time in which the trace was written. This is a count of the number of 0.41667ms word-times that have occurred since the emulator was "powered on."

**&#x0394;WT** &ndash; shows the number of word-times that have elapsed since the start of the current instruction. For an `End Op` line, this is the total number of word-times for all phases of the instruction, including disk latency for fetching the instruction word and for fetching the operand. For other trace lines, it is the number of word-times elapsed thus far in the instruction's execution.

**Sector** &ndash; shows the current physical disk sector address as _track_ **:** _sector_. Note that this is shown in terms of LGP-21 disk sectoring, so _track_ goes from 0-31 and _sector_ goes from word 0-127. For an `End Op` line, this indicates the location of the disk where the _next_ instruction will begin searching for its instruction word.

**Addr** &ndash; shows the current _logical_ disk address, i.e., the address as used by software, as a plain decimal number from 0-4095.

**TTSS** &ndash; shows the current _logical_ disk address in LGP-21 "track/sector decimal" format (TTSS). For an `End Op` line line, this is the address at which the _next_ instruction begins searching for its instruction word.

**R reg** &ndash; for an `End Op` line, shows the contents of the R (current instruction word) register in `fgjkqw` hexadecimal.

**Mnemonic** &ndash; shows the instruction from the **R reg** column disassembled as an op code mnemonic letter and the operand address in TTSS format.

**Accumulator/Operand** &ndash; these two columns show the current value of the A (accumulator) register in decimal and `fgjkqw` hexadecimal. For an `End Op` line, this is the value of the accumulator at the termination of the instruction.

**Indicators** &ndash; shows the state of three flip-flops in the Processor. A `+` indicates the flip-flop is set (1); a `-` indicates the flip-flop is reset (0).
  - OF&plusmn; indicates the state of arithmetic overflow in the high-order bit of the C register.
  - Q1&plusmn; indicates the state of the Q1 flip-flip, which is the high-order bit in the Q register.
  - Q2&plusmn; indicates the state of the Q2 flip-flop, which is the second highest-order bit in the Q register.

The primary need for the Q1 and Q2 indicators is in diagnosing internal emulator problems. They are seldom useful when diagnosing LGP-21 program issues.
