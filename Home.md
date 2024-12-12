# FXCoreMP
This project implements 3 major tools to enhance [FXCore DSP](https://www.experimentalnoize.com/product_FXCore.php) assembler development. Each of these tools can be used independently or together.

## FXCore Macro Processor
This is a macro-substitution language for the FXCore DSP assembler similar to
how the C/C++ preprocessor adds macro capabilities to C and C++ language files. Before the development
of this processor, an attempt was made to leverage the C preprocessor for this purpose. Shortcomings of that
approach inspired the creation of this preprocessor specifically designed for the FXCore assembly language. See the [Macro Processor Introduction](Macro-Language-Introduction) page for more details.

## TOON Alternative Assembler Syntax
TOON (Target Of Operations Notation) is an alternative assembler language syntax that is more expressive, simplifies common operations, and makes it easier to understand the sequence of operations and branching that makes up an FXCore program. The TOON syntax can be freely mixed with FXCore assembler syntax and can greatly increase the readability and intuitive understanding of FXCore assembler source code. See the [TOON](TOON-Alternative-Assembler-Syntax) page for details.

## Eclipse IDE Support
This feature provides support for writing FXCore assembler code in the [Eclipse IDE](https://eclipseide.org/). This includes integration into the Eclipse project/folder mechanisms, syntax coloring, and running the assembler toolchain (including macro and TOON processing) inside the IDE. Developing FXCode assembler in Eclipse provides access to a wide range of development tools such as version control, project organization, etc.

# Documentation:

[Macro Language Introduction](Macro-Language-Introduction)<br>
[Macro Language Usage](Macro-Language-Usage)<br>
[Example Macros](Example-Macros)<br>
[TOON Alternative Syntax](https://github.com/cabintech/FXCoreMP/wiki/TOON-Alternative-Assembler-Syntax)<br>
[TOON Syntax Reference](Toon-Syntax-Reference)<br>
[Eclipse IDE Support](Eclipse-IDE-Support)<br>
[Installation](Installation)<br>

[Why another macro preprocessor?](Why-FXCoreMP)
