<!-- TOC start (generated with https://github.com/derlin/bitdowntoc) -->

- [Introduction](#introduction)
- [Using Eclipse for FXCore Development](#using-eclipse-for-fxcore-development)
   * [Create a New Eclipse Project](#create-a-new-eclipse-project)
   * [Assemble the Sample Program](#assemble-the-sample-program)
   * [Assemble + Run](#assemble-run)
   * [Assemble + Program](#assemble-program)

<!-- TOC end -->

# Introduction

The FXCore tooling comes with some customizations for the Notepad++ Windows editor (syntax coloring and launching the assembler). This is useful but Notepad++ is not a full software development environment. This section describes support for writing FXCore assembler code in the [Eclipse IDE](https://eclipseide.org/). There are many advantages to using a full IDE (Eclipse) over a customized editor (Notepad++). Just a few features we find particularly useful in our development of FXCore code:
* Everything is visible in one window including source code, directories and files, output from the assembler, etc.
* Eclipse is available on multiple platforms including Windows, MacOS, and Linux.
* Eclipse organizes code into projects to easily navigate and see all the related source files in one view.
* Eclipse has out-of-the-box integration with popular version control systems like Git, GitHub, CVS, and others. This simplifies and automates backup and versioning of source files.
* Running the assembler is smoother with output visible in the IDE itself. No additional window is opened.
* Eclipse has an entire ecosystem of plugins and support tools for software development tasks.

The FXCoreMP repo contains a number of Eclipse configuration files to support FXCore programing in the /eclipse directory. Installing them is described in the following sections. It is highly recommended to use a current version of Eclipse (2024.5 or later) as support for these configurations was significantly improved. These instructions will assume a fresh Eclipse install, but this can also be done on a existing installation (adding FXCore support will not disturb any Eclipse support for other languages). These steps are shown on Windows, but should work on any OS supported by Eclipse.

When completed, Eclipse support for FXCore development consists of the following features:
* Recognition of FXCore assembler source file types `*.fxc`, `*.fxc-mp`, `*.fxm`, `*.fxo`, and `*.toon`.
* Syntax coloring of FXCore assembler code including macro statements and TOON syntax.
* Start/end bracket highlighting for `{...}` , `(...)` , and `[...]`
* Quick launching of the toolchain to run the assembler (and optionally run or program a USB attached FXCore)
* Viewing of toolchain output directly in the Console window of Eclipse
* Build artifacts are created in a /bin directory of the project so the source directory does not get cluttered with intermediate files and simplifies version control with tools like GitHub.

# Using Eclipse for FXCore Development

The best way to understand how to use Eclipse for FXCore development is to walk through creating a sample Eclipse project, create a sample FXCore program, and then run the tool chain to assemble that code and produce a HEX file (or directly load into an attached FXCore device).

## Create a New Eclipse Project

Navigate to _File -> New -> Project..._

In the list of project types select _General -> Project_ and click _Next_.

![image](https://github.com/user-attachments/assets/cfe923be-de1e-415a-8b61-fb0f10535978)

Enter a project name such as `FXCTest` and click _Finish_ to create the new project. It will now appear in the _Project Explorer_ pane of Eclipse.

Right-click on the FXCTest project and select _New -> File_

The File dialog will have the FXCTest project selected as the location for the new file. Enter a file name such as `SamplePgm.fxc` (note the filename must end in `.fxc` for it to be recognized by Eclipse as an FXCore assembler file).

The new file appears in the Project Explorer under the FXCTest project, and the editor window is opened on the new (empty) file.
Notice that the icon for the new file looks like the one shown (a document with braces). This verifies that Eclipse has opened the file with the _Generic Editor_ as required for FXCore syntax support.

![image](https://github.com/user-attachments/assets/56ce46bb-7926-4445-b2d5-d2c8f331ec6e)

Copy and paste the following code into the editor window: [SamplePgm.fxc](https://github.com/cabintech/FXCoreMP/blob/main/test/SamplePgm.fxc)

Notice the syntax coloring (comments are in green, assembler directives are purple, etc.).

![image](https://github.com/user-attachments/assets/98877c67-187b-48b1-b001-30f856782693)

## Assemble the Sample Program

Before running the assembler, verify that the _Console_ view is visible in one of the Eclipse window panes (tab groups). Depending on the arrangement of panes in the Eclipse window there may or may not be a _Console_ tab. This is where the assembler message will be shown so you will want that tab available. If there is no _Console_ tab visible, use the Window -> Show View -> Console option to show a console tab. You can drag/drop it between panes to place it where you want. This is our preferred view layout. Notice the _Console_ tab in the lower right pane. The only views you need for FXCore development are _Project Explorer_ and _Console_. The rest are optional and you may or may not find them useful depending on your development needs.

![image](https://github.com/user-attachments/assets/645b58cc-8037-4a8b-afdf-13276b03d6f0)

To run the assembler, click anywhere in the SamplePgm source code (this ensures that the source file is the currently selected resource). Then select _Run -> External Tools -> FXCore – Assemble Only_. You can also use the convenient _External Tools_ pulldown menu 
![image](https://github.com/user-attachments/assets/6c78a683-d3fa-458a-abe2-4c0bcca97a82)
 from the toolbar at the top. 

The _Console_ view will show the messages produced by all the tools in the chain (macro expander, TOON processor, FXCore preprocessosr, and FXCore assembler). Also notice that a `/bin` directory was created in the project folder. All the files created by the tool chain are placed in this directory.

![image](https://github.com/user-attachments/assets/9878e4e1-1490-4ee9-b1d3-0d4ceb815cc6)

A number of files files of interest are created in the `/bin` directory, some are useful for debugging:
* `.hex` - This is the assembler output containing the basic machine code to program the FXCore.
* `.lst` – This file contains the assembler output listing. The FXCore assembler does not, in general, output error messages to the console. The console will just indicate “assembly failed”. Examine this listing file to locate the actual assembler error messages.
* `.fxc-mp` – This the source code after macro expansion and TOON translation. This can be useful to understand how macros were expanded and debug macro problems.
* `.fxo` – This is the source code after macro expansion, TOON translation, and FXCore preprocessor (library) expansion. This is the ultimate input source file to the assembler. Assembler errors that give line numbers are referenced to this file.

There are two additional ways to run the assembler in Eclipse. These require that an FXCore chip be connected to the computer running Eclipse via a USB connection (see the [FXCore ICP]( https://cabintechglobal.com/fxcore-icp) (In Circuit Programmer) device for details).

## Assemble + Run
Instead of (just) producing a HEX file, the assembler can load the assembled program into an attached FXCore memory and run it. This is the “FXCore – Assemble + Run in memory” option. 

Make sure the source file is selected in the Eclipse window, then _Run -> External Tools -> FXCore – Assemble + Run in memory_. 

The usual tool chain will be run, then the assembler will load the program into the attached FXCore and execute it. Note the messages in the _Console_ window:

![image](https://github.com/user-attachments/assets/c5643c0e-54f9-43cb-998e-55eac22c601e)

The assembler will keep the program running in the FXCore until a key is pressed in the _Console_ window. To end the program, click anywhere in the _Console_ window and press RETURN. The assembler will close the connection to the FXCore (which will then resume running the program currently selected by the hardware):

![image](https://github.com/user-attachments/assets/5744206a-6794-494c-94de-8ed1b3dba678)

## Assemble + Program

This will run the tool chain and then instruct the assembler to save the assembled program into one of 16 possible program locations in the FXCore chip. 

To save a program into an FXCore program location, _Run -> External Tools -> FXCore – Assemble + Program_.

A dialog will be displayed to ask which of the 16 memory locations (0-15) are to be used. Enter a number between 0 and 15:

![image](https://github.com/user-attachments/assets/c8c4b198-a221-421c-af98-b461fb49845a)

Click OK and the tool chain will be run and the selected memory location will be updated with the newly assembled program:

![image](https://github.com/user-attachments/assets/badfb98f-2b02-4a96-bb7a-de252a6c2863)

The assembler terminates after the programming is complete.


