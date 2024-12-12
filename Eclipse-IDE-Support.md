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

# Installation

## Step -1: Clone This Repo

TBD: (Download ZIP from release page?)

## Step 0: Install Eclipse
Download and install the most recent stable version of Eclipse from [https://www.eclipse.org/downloads/packages/installer](https://www.eclipse.org/downloads/packages/installer).

You can use any of the Eclipse IDE packages for FXCore development (Eclipse for Java, Eclipse for C++, etc). Once installed launch Eclipse and select a directory for the Eclipse workspace.

## Step 1: Configure Content Types
Eclipse contains many editors for different types of files. This step will associate FXCore files with the editor that (in a later step) will be customized to understand FXCore assembly language syntax. 

Navigate to _Window -> Preferences -> General -> Content Types_. 
Expand the **Text** node and then click **Add Child**:

![image](https://github.com/user-attachments/assets/99fc4843-ce86-4857-8e59-299a582c6065)

Give the new content type the name “FXCore” and click OK.

![image](https://github.com/user-attachments/assets/d3e1d5c6-efe2-413f-95de-1db3747185a4)

Notice the FXCore content type now appears under the Text node:

![image](https://github.com/user-attachments/assets/3129d30f-84f1-4316-b301-876c3278ce98)

With the FXCore content type selected, add the following file associations by clicking the _Add..._ button in the File Associations section. Add them one at a time until all the following are in the associations list:
* `*.fxc`
* `*.fxc-mp`
* `*.fxm`
* `*.fxo`
* `*.lst`
* `*.toon`

![image](https://github.com/user-attachments/assets/e64a335c-f17a-4728-a467-8125b52ca60c)

Click “Apply and Close” to save the new content type and associations.

## Step 2: Associate File Type to Generic Editor
Now tell Eclipse to use the _Generic Editor_ for all FXCore files.

Navigate to _Window -> Preferences -> General -> Editors -> File Associations_

**(Repeat the following for all 6 file types)** 

Click the “Add…” button to add a new file type:

![image](https://github.com/user-attachments/assets/173b2832-bfb1-4e78-b919-7549eeaf8059)

Enter the file type as a pattern, the same as was done in the Content Type configuration:

![image](https://github.com/user-attachments/assets/1317f6ae-1eb2-4ba7-9db2-8f4621b673e2)

Click OK and notice that Eclipse automatically associated 2 editors to the type (because the FXCore content type is a subtype of “Text” which has 2 editors). The 2 editors are shown in the _Associated Editors_ section of the dialog. Select the **Generic Code Editor** and click the _Default_ button so that this editor will be used to open files of this type. The Generic Editor will move to the top of the list:

![image](https://github.com/user-attachments/assets/11936f09-352b-4035-b51d-d2bf66bccc20)

Repeat the above steps for all 6 file types.

When all file types have been added and their default editors set to _Generic Editor_ click _Apply and Close_ to save the changes.

## Step 3: Customize the Generic Editor
These steps will configure the Generic Editor to recognize the syntax (“grammar”) of FXCore assembly code including FXCoreMP macros and TOON statements. Once the grammar is understood by the editor, a “theme” is used to color various parts of the syntax to make the code more readable. The FXCoreMP project supplies two themes to choose from, one which is very similar to the Notepad++ coloring supplied by the FXCore toolset, and another that more closely resembles common coloring themes used in other Eclipse editors (e.g. Java code). You can use whichever you prefer, and you can modify them to your own preferences.

Navigate to _Window -> Preferences -> TextMate -> Grammar_

Click the _Add…_ button and then _Browse Flesystem..._ to select the `FXCore.tmLanguage` grammar file from the `/eclipse` directory of this repo. Note the Name, Scope, and File types fields get filled in on the grammar file dialog:

![image](https://github.com/user-attachments/assets/42122e8a-73f5-4700-aa77-ee7497fb0b1f)

Click _Finish_ to complete the import of the FXCore grammar definition.

Now we add the **theme** to color the FXCore syntax in the Generic Editor.

Navigate to the _Theme_ section of the _TextMate_ preferences:

![image](https://github.com/user-attachments/assets/0b060563-5a0e-4a3c-a812-3c654df01885)

Click the _Add..._ button and select one of the `.css` files from the `/eclipse` subdirectory of this repo, e.g. one of:
* `FXCore-NPP-TextMate-Theme.css`
* `FXCore-TextMate-Theme.css`

The first file (`...-NPP-...`) emulates the coloring of Notepad++, the second file is more typical Eclipse syntax colors, similar to the Eclipse Java editor.

The FXCore theme is now shown in the list of TextMate themes:

![image](https://github.com/user-attachments/assets/5a3f1610-8a5e-4f18-a0a2-bfcee7184a1a)

Note that due to a (bug or limitation) of Eclipse, the preview on the Theme page will not work, but you can switch back to the Grammar page, select the `source.fx.core` grammar and type or paste some FXCore assembly code into the preview window to see the syntax coloring:

![image](https://github.com/user-attachments/assets/4181489d-2765-4d3d-9113-cf53aabcc897)

Click “Apply and Close” to save the grammar and theme settings.

## Step 4: Assembler Integration

In this step we will configure some menus to run (“launch”) the FXCoreMP macro processor and assembler. In Eclipse terminology the FXCore tools are _External Tools_ and are configured separately from built-in language tools like Java.

The FXCoreMP repo has Eclipse `*.launch` files that can be imported to automatically configure the proper external tools run configurations. These are configured to run the `build/assemble.cmd` file which in turn runs each step of the process (macro/TOON processor, FXCore preprocessor, and finally the FXCore assembler).

Navigate to _File -> Import -> Run/Debug -> Launch Configurations_. 

Click _Next >_ and then _Browse_ to and locate the `/eclipse` directory of this repo. This selects the directory that contains the `.launch` files. The directory name will appear with a checkbox next to it in the _Import Launch Configurations_ dialog:

![image](https://github.com/user-attachments/assets/5ec28ca9-3c4c-4e56-8f7a-fc3a57c5bdc2)

Check the box by the folder icon and all the launch configurations in that directory will be shown and selected for import:

![image](https://github.com/user-attachments/assets/1e959075-0426-4c4f-a32d-5f4ee369547c)

Click _Finish_ to complete the import of the launch configurations.

Now make those 3 external tool launch configurations easy to access on the toolbar:

Select the drop-arrow next to the _External Tools_ icon ![image](https://github.com/user-attachments/assets/6c78a683-d3fa-458a-abe2-4c0bcca97a82) on the toolbar. Note it is the icon with the red toolbox (the run icon without the toolbox is for built-in Eclipse tools):

![image](https://github.com/user-attachments/assets/d51aeaca-41e3-4d4b-9867-68aed1579c16)

From the drop menu select _Organize Favorites_. On the Favorites dialog click the _Add..._ button. The 3 launch configurations that were imported are displayed. Click _Select All_ to add them all to the favorites list:

![image](https://github.com/user-attachments/assets/a6a311d6-e836-4a37-8e49-35336bc35c67)

Click _OK_ to add the configurations to the favorites list. Now use the up/down buttons to put the most used at the top. We prefer this sequence of favorites:

![image](https://github.com/user-attachments/assets/35caa730-806c-45e5-9558-34f4ba90d368)

Click OK to save the favorites list.

Verify the favorites list by again selecting the pulldown arrow on the _External Tools_ toolbar icon ![image](https://github.com/user-attachments/assets/6c78a683-d3fa-458a-abe2-4c0bcca97a82) and observe that the 3 launches are now available directly on the droplist:

![image](https://github.com/user-attachments/assets/0c3d5373-a837-4a45-8730-83ff41de085e)

### Modify Launch Configurations
The provided `.launch` files make some assumptions about project and directory names. It is likely you will need to update them to work on your specific system.

From the _External Tools_ pulldown toolbar icon ![image](https://github.com/user-attachments/assets/6c78a683-d3fa-458a-abe2-4c0bcca97a82), select _External Tools Configuration..._:

![image](https://github.com/user-attachments/assets/880a177d-0bdf-4c5e-bdac-831b9cca891e)

The external tools launch configuration dialog will be shown. You many need to update file system directory names in the _Location_ and _Working Directory_ fields. You many need to update those fields for your specific project names or directory locations. Note that the _Location_ must resolve to the full path and name of the `assemble.cmd` file as supplied in the /build directory of this repo.

![image](https://github.com/user-attachments/assets/8810590c-ccfa-4e83-961a-db91f2d3fb54)

You will need to make the same changes in all 3 FXCore launch configurations (they are identical except for the last argument passed to the assembler).



Use of these launch menu items is described in the **Using Eclipse** section below.

## Step 5: Keep Grammar and Theme Files
This is not an installation step, but a reminder that the configuration of the grammar and color themes done in the prior steps simply instructs Eclipse to load those from the files that were specified. Every time Eclipse is started it will expect to find those files in the same place, so do not move or rename those files.

Unlike the grammar and themes, the launch configurations were “imported” meaning they were copied into the Eclipse internal configuration files and the `.launch` files are no longer needed after being imported.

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


