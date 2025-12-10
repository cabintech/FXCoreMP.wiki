# FXCoreMP
This project implements 3 major tools to enhance [FXCore DSP](https://www.experimentalnoize.com/product_FXCore.php) assembler development. Each of these tools can be used independently or together. See the [[Installation]] page for downloading, installing, and configuration instructions for all the tools.

## 1. FXCore Macro Processor
This is a macro-substitution language for the FXCore DSP assembler similar to
how the C/C++ preprocessor adds macro capabilities to C and C++ language files. Before the development
of this processor, an attempt was made to leverage the C preprocessor for this purpose. Shortcomings of that
approach inspired the creation of this preprocessor specifically designed for the FXCore assembly language. See the [Macro Language Introduction](Macro-Language-Introduction) page for more details.

## 2. TOON Alternative Assembler Syntax
TOON (Target Of Operations Notation) is an alternative assembler language syntax that is more expressive, simplifies common operations, and makes it easier to understand the sequence of operations and branching that makes up an FXCore program. The TOON syntax can be freely mixed with FXCore assembler syntax and can greatly increase the readability and intuitive understanding of FXCore assembler source code. See the [TOON Language Overview](https://github.com/cabintech/FXCoreMP/wiki/TOON-Language-Overview) page for details.

## 3. Eclipse IDE Support
This feature provides support for writing FXCore assembler code in the [Eclipse IDE](https://eclipseide.org/). This includes integration into the Eclipse project/folder mechanisms, syntax coloring, and running the assembler toolchain (including macro and TOON processing) inside the IDE. Developing FXCore assembler in Eclipse provides access to a wide range of development tools such as version control, project organization, etc. See the [Eclipse IDE Support](Eclipse-IDE-Support) page for details.

# Documentation

See the sidebar for links to documentation for all the tools and installation instructions.
