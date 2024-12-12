The FXCore tooling comes with some customizations for the Notepad++ Windows editor (syntax coloring and launching the assembler). This is useful but Notepad++ is not a full software development environment. This section describes support for writing FXCore assembler code in the [Eclipse IDE](https://eclipseide.org/). There are many advantages to using a full IDE (Eclipse) over a customized editor (Notepad++). Just a few features we find particularly useful in our development of FXCore code:
* Everything is visible in one window including source code, directories and files, output from the assembler, etc.
* Eclipse is available on multiple platforms including Windows, MacOS, and Linux.
* Eclipse organizes code into projects to easily navigate and see all the related source files in one view.
* Eclipse has out-of-the-box integration with popular version control systems like Git, GitHub, CVS, and others. This simplifies and automates backup and versioning of source files.
* Running the assembler is smoother with output visible in the IDE itself. No additional window is opened.
* Eclipse has an entire ecosystem of plugins and support tools for software development tasks.

The FXCoreMP repo contains a number of Eclipse configuration files to support FXCore programing in Eclipse. It is highly recommended to use a current version of Eclipse (2024.5 or later) as support for these configurations was significantly improved. These instructions will assume a fresh Eclipse install, but this can also be done on a existing installation. This will not disturb any Eclipse support for other languages, this only adds support for FXCore assembler, macro, and TOON syntax files. These steps are shown on Windows, but should work on any OS supported by Eclipse.

## Step 1: Install Eclipse
Download and install the most recent stable version of Eclipse from [https://www.eclipse.org/downloads/packages/installer](https://www.eclipse.org/downloads/packages/installer).

You can use any of the Eclipse IDE packages for FXCore development (Eclipse for Java, Eclipse for C++, etc).