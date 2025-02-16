**Contents**
<!-- TOC start (generated with https://github.com/derlin/bitdowntoc) -->

- [FXCoreMP ZIP File Installation](#fxcoremp-zip-file-installation)
- [Configuring the Macro/TOON Processor](#configuring-the-macrotoon-processor)
   * [Java Installation](#java-installation)
   * [Macro/TOON Processor Configuration](#macrotoon-processor-configuration)
   * [Notepad++ Syntax Highlighting for Macros and TOON](#notepad-syntax-highlighting-for-macros-and-toon)
   * [Update Command Line Build Tools](#update-command-line-build-tools)
- [Eclipse IDE Configuration](#eclipse-ide-configuration)
   * [Step 0: Install Eclipse](#step-0-install-eclipse)
   * [Step 1: Configure Content Types](#step-1-configure-content-types)
   * [Step 2: Associate File Type to Generic Editor](#step-2-associate-file-type-to-generic-editor)
   * [Step 3: Customize the Generic Editor](#step-3-customize-the-generic-editor)
   * [Step 4: Assembler Integration](#step-4-assembler-integration)
      + [Modify Launch Configurations](#modify-launch-configurations)
   * [Step 5: Keep Grammar and Theme Files](#step-5-keep-grammar-and-theme-files)

<!-- TOC end -->
# FXCoreMP ZIP File Installation

The FXCoreMP tools enhance the function of the FXCore assembler tools supplied by Experimental Noize. It is required
that those base assembler tools be installed before installing and configuring FXCoreMP. Verify that the assembler
tools are working before proceeding with this installation. **FXCoreMP requires the [FXCore Assembler tools](https://www.experimentalnoize.com/product_FXCore.php) version 2025.1 or later.**

Installing the FXCoreMP tools begins with unzipping the `install.zip` file found on the [latest release page](https://github.com/cabintech/FXCoreMP/releases/latest) into an
empty directory. This will unpack several files and subdirectories that are used in the following configuration steps.

# Configuring the Macro/TOON Processor

In general the macro (and TOON) processor is used as part of a sequence of tools (the "tool chain") to completely assemble
source code into a HEX file suitable for loading into the FXCore. The tool chain consists of several programs
each of which takes an input file, performs some transformation on it, and writes an output file, which is then
the input for the next program in the chain.

It is recommended that the macro processor be the first tool in the chain as it allows macros (and TOON syntax statements) to expand into
code that could use FXCore library functions. The sequence of tools to complete an assembly process is shown
below. The file extensions shown are only by convention but helps identify files that are built at each stage of
the process. This can aid debugging assembler errors.

| Step | Input File | Program | Output File |
|------|------------|---------|-------------|
| 1 | myfile.xfc | Text Editor<br>Notepad++ | myfile.xfc |
| 2 | myfile.xfc | Macro+TOON Processor<br>FXCoreMP | myfile.xfc-mp |
| 3 | myfile.xfc-mp | FXCore Preprocessor<br>FXCorePreProc | myfile.fxo |
| 4 | myfile.fxo | Assembler<br>FXCoreCmdAsm | myfile.hex |

At this time FXCoreMP has been tested only on Windows. Since there is nothing inherently platform specific about it,
it should be possible to run it on any platform that supports Java including Windows, MacOS, and Linux.

The following sections describe how to install the Java runtime environment, FXCoreMP, and modify the
assembler scripts to run FXCoreMP as the first step in the tool chain.

## Java Installation

The FXCoreMP program is written in Java and requires a Java runtime to be installed. Any Java version 17 or above
should work (see the [OpenJDK site](https://jdk.java.net/) for current Java version downloads for most platforms).
To verify your Java installation run the command `java --version` from a command line. If the command is not
found you need to add it to your PATH or install Java on your system. If it is found, verify the version is at least 17. For example:

```
> java --version
java 18 2022-03-22
Java(TM) SE Runtime Environment (build 18+36-2087)
Java HotSpot(TM) 64-Bit Server VM (build 18+36-2087, mixed mode, sharing)
```

## Macro/TOON Processor Configuration

The macro and TOON processor is fully contained in a single JAR file (FXCoreMP.jar). Several Windows CMD files are provided
to run it, or it can be invoked as part of the tool chain (recommended) from the assemble.cmd script supplied with the Experimental Noize tools.

The following
Windows .CMD scripts are provided in the root directory of the install ZIP:
* `macro <input-file> <output-file>` This runs the macro processor followed by the TOON processor on the given input file. The
final resulting source code is written to the output file. 
* `toon2asm <input-file> <output-file>` This translates any TOON statements in the input file to FXCore assembler statements in the output
file. Any line that is not a TOON statement is passed to the output file unchanged.
* `asm2toon <input-file> <output-file>` This runs the TOON translator in "reverse" mode. It translates any FXCore assembler statements
in the input file to equivalent TOON statements in the output file. Any input line that has no TOON translation or is otherwise not 
recognized is passed to the output unchanged.
* `fxcoremp-assemble <args>` This script runs the complete tool chain of macro processor, TOON processor, FXCore preprocessor, and FXCore assembler. The result is a HEX file ready for programming the FXCore. See the comments in the script for the list of arguments. This script is similar to that provided in the FXCore toolset, but places all build files in a /bin directory so the source directory remains unmodified. This can be helpful when using a source management system like `git` because you can easily exclude the entire /bin directory from version control. This is the preferred way to run the tool chain if using the [[Eclipse IDE Support]] feature for development.

Example:
<pre>
C:\temp>macro "MyPgm.fxc" "MyPgm.fxc-mp"
FXCoreMP processing completed (macros, toon [TOON-->ASM])
  Errors:             0
  Included files:     0
  Macro definitions:  2
  Output lines:       214 (C:\temp\MyPgm.fxc-mp)
</pre>

If file names do not include a path, the current directory is assumed. For all the above commands it is recommended that the file names be enclosed in double quotes `"`. 

It is also possible to directly invoke the program without a script. This invocation may be preferred when integrating into an existing toolchain. 
```
java -jar FXCoreMP.jar "input-file" "output-file" --nomacro --notoon --annotate --reversetoon --debug=info
```
The `--` arguments are optional:
* `--nomacro` Do not run the macro processor. If not specified, macro processing is run.
* `--notoon` Do not run the TOON processor. If not specified, TOON processing is run.
* `--reversetoon` This options runs a reverse-toon translation, that is, it reads in FXCore assembler statements and writes out equivalent TOON statements. This can be used to quickly convert existing assembler programs into the TOON format without manual recoding. 
* `--debug=info` Causes the program to output a summary of the translation when it completes, otherwise there is no console output unless an error occurs. 

If no options are specified, the macro processor is run first, followed by the TOON processor to produce assembler-ready source. Nothing is written to the console.

To run this in a tool chain and detect failures, the TOON translator will set a process exit code as follows:
- `0` No errors, output file has been written
- `1` Input files are not specified or not found
- `2` Syntax error in the input file
- `3` An unexpected failure

## Notepad++ Syntax Highlighting for Macros and TOON

The [FXCore assembler tools from Experimental Noize](https://www.experimentalnoize.com/product_FXCore.php) include configuration files for Notepad++ on Windows for editing assembler files. The configuration files
supply syntax highlighting instructions for the editor. This project includes an updated configuration file `notepadpp/FXCoreAsmUDL.xml` which adds
syntax highlighting support for macros and TOON statements. This XML file should be copied into the FXCore tools `userDefinedLangs' subdirectory and replaces the one supplied by Experimental Noize. This allows Notepad++ to properly syntax color TOON and macro statements:
* $macro and $endmacro are colored brown and can be collapsed with +/- markers in the left gutter of the editor
* Macro argument substitutions in the body of a macro definition (e.g. `${argname}`) are italicized 
* Macro invocations (e.g. `$MYMACRO(a, b,c)` are colored violet
* TOON conditional branching expression operators (e.g. `>=0`) are colored red
* TOON `IF` and `GOTO` keywords, and the `=` assignment operator are colored red

## Update Command Line Build Tools

You can modify the FXCore `assemble.cmd` script (part of the FXCore tools distribution) to run the macro processor as the first step. The lines that have
been added or modified are noted in the comments: 

```winbatch
@rem passed order is: full_current_path current_directory name_part preproc_library_path assembler_directive assembler_directive
@echo off
rem if old .fxo exists delete it
IF EXIST "%~2\%~3.fxo" (
 del "%~2\%~3.fxo"
)

rem ADDED if old .fxo-mp exists delete it
-IF EXIST "%~2\%~3.fxo-mp" (
 del "%~2\%~3.fxo-mp"
)

rem ADDED Macro processor: reads .fxc and outputs .fxc-mp
java -jar "%~dp0FXCoreMP.jar" "%~2\%~3.fxc" "%~2\%~3.fxc-mp"
if not %errorlevel% EQU 0 (
	echo ERROR running macro processor
	color 4F
	pause
)

rem MODIFIED NEXT LINE run the preprocessor on the .fxc-mp file, outputs .fxo file
"%~dp0FXCorePreProc.exe" -l %4 %~2\%~3.fxc-mp
if not %errorlevel% EQU 0 (
	echo ERROR running preprocessor see %~3.fpl
	color 4F
	pause
) else (
	rem preprocessor ran fine now assemble the new .fxo file
	"%~dp0FXCoreCmdAsm.exe" %5 %6 -a "%~2\%~3.fxo"
	if %errorlevel% EQU 0 (
		echo. & echo NO ERRORS 
		pause
	) Else ( 
		echo. & echo ERROR FAILED &color 4F 
		pause
	)
)
```
# Eclipse IDE Configuration

The FXCoreMP project contains a number of Eclipse configuration files to support FXCore programing in the Eclipse IDE (Integrated Development Environment). Installing these configuration files into Eclipse is described in the following sections. It is highly recommended to use a current version of Eclipse (2024.5 or later) as support for these configurations was significantly improved. These instructions will assume a fresh Eclipse install, but this can also be done on a existing installation (adding FXCore support will not disturb any Eclipse support for other languages). These steps are shown on Windows, but should work on any OS supported by Eclipse.

See the [Eclipse Support](Eclipse-IDE-Support) page for instructions on how to use Eclipse for FXCore development.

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
* <code>*.fxc</code>
* <code>*.fxc-mp</code>
* <code>*.fxm</code>
* <code>*.fxo</code>
* <code>*.lst</code>
* <code>*.toon</code>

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

Click the _Add…_ button and then _Browse Flesystem..._ to select the <code>FXCore.tmLanguage</code> grammar file from the <code>/eclipse</code> subdirectory of the FXCoreMP installation. Note the Name, Scope, and File types fields get filled in on the grammar file dialog:

![image](https://github.com/user-attachments/assets/42122e8a-73f5-4700-aa77-ee7497fb0b1f)

Click _Finish_ to complete the import of the FXCore grammar definition.

Now we add the **theme** to color the FXCore syntax in the Generic Editor.

Navigate to the _Theme_ section of the _TextMate_ preferences:

![image](https://github.com/user-attachments/assets/0b060563-5a0e-4a3c-a812-3c654df01885)

Click the _Add..._ button and select one of the <code>.css</code> files from the <code>/eclipse</code> subsubdirectory of the FXCoreMP installation directory, e.g. one of:
* <code>FXCore-NPP-TextMate-Theme.css</code>
* <code>FXCore-TextMate-Theme.css</code>

The first file (<code>...-NPP-...</code>) emulates the coloring of Notepad++, the second file is more typical Eclipse syntax colors, similar to the Eclipse Java editor.

The FXCore theme is now shown in the list of TextMate themes:

![image](https://github.com/user-attachments/assets/5a3f1610-8a5e-4f18-a0a2-bfcee7184a1a)

Note that due to a (bug or limitation) of Eclipse, the preview on the Theme page will not work, but you can switch back to the Grammar page, select the <code>source.fx.core</code> grammar and type or paste some FXCore assembly code into the preview window to see the syntax coloring:

![image](https://github.com/user-attachments/assets/4181489d-2765-4d3d-9113-cf53aabcc897)

Click “Apply and Close” to save the grammar and theme settings.

## Step 4: Assembler Integration

In this step we will configure some menus to run (“launch”) the FXCoreMP macro processor and assembler. In Eclipse terminology the FXCore tools are _External Tools_ and are configured separately from built-in language tools like Java.

The _eclipse_ subdirector of the FXCoreMP install directory has Eclipse <code>*.launch</code> files that can be imported to automatically configure the proper external tools run configurations. These are configured to run the <code>build/assemble.cmd</code> file which in turn runs each step of the process (macro/TOON processor, FXCore preprocessor, and finally the FXCore assembler).

Navigate to _File -> Import -> Run/Debug -> Launch Configurations_. 

Click _Next >_ and then _Browse_ to and locate the <code>/eclipse</code> subdirectory of the FXCoreMP install directory. This selects the directory that contains the <code>.launch</code> files. The directory name will appear with a checkbox next to it in the _Import Launch Configurations_ dialog:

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
The provided <code>.launch</code> files make some assumptions about project and directory names. It is likely you will need to update them to work on your specific system.

From the _External Tools_ pulldown toolbar icon ![image](https://github.com/user-attachments/assets/6c78a683-d3fa-458a-abe2-4c0bcca97a82), select _External Tools Configuration..._:

![image](https://github.com/user-attachments/assets/880a177d-0bdf-4c5e-bdac-831b9cca891e)

The external tools launch configuration dialog will be shown. You many need to update file system directory names in the _Location_ and _Working Directory_ fields. You many need to update those fields for your specific project names or directory locations. Note that the _Location_ must resolve to the full path and name of the <code>assemble.cmd</code> file as supplied in the /build subdirectory of the FXCoreMP installation directory.

![image](https://github.com/user-attachments/assets/8810590c-ccfa-4e83-961a-db91f2d3fb54)

You will need to make the same changes in all 3 FXCore launch configurations (they are identical except for the last argument passed to the assembler).

Use of these launch menu items is described in the [Using Eclipse](Eclipse-IDE-Support#using-eclipse-for-fxcore-development) page.

## Step 5: Keep Grammar and Theme Files
This is not an installation step, but a reminder that the configuration of the grammar and color themes done in the prior steps simply instructs Eclipse to load those from the files that were specified. Every time Eclipse is started it will expect to find those files in the same place, so do not move or rename those files.

Unlike the grammar and themes, the launch configurations were “imported” meaning they were copied into the Eclipse internal configuration files and the <code>.launch</code> files are no longer needed after being imported.
