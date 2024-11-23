# FXCoreMP
This project implements a macro-substitution language for the [FXCore DSP Assembler](https://www.experimentalnoize.com/product_FXCore.php) similar to
how the C/C++ preprocessor adds macro capabilities to C and C++ language files. Before the development
of this processor, an attempt was made to leverage the C preprocessor for this purpose. Shortcomings of that
approach inspired the creation of this preprocessor specifically designed for the FXCore assembly language.

As of V1.1, the FXCoreMP project also implements an optional [Target Of Operation Notation (TOON)](TOON-Alternative-Assembler-Syntax) alternative assembler syntax.
The TOON syntax can be freely mixed with FXCore assembler syntax and can greatly increase the
readability and intuitive understanding of FXCore assembler source code. See the [TOON](TOON-Alternative-Assembler-Syntax) page for details.

Documentation:

[Macro Language Introduction](Macro-Language-Introduction)<br>
[Macro Language Usage](Macro-Language-Usage)<br>
[Example Macros](Example-Macros)<br>
[TOON Alternative Syntax](https://github.com/cabintech/FXCoreMP/wiki/TOON-Alternative-Assembler-Syntax)<br>
[TOON Syntax Reference](Toon-Syntax-Reference)<br>
[Installation]()<br>

[Why another macro preprocessor?](../../wiki/Why-FXCoreMP)
