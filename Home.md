# FXCoreMP Macro Processor
This processor implements a macro-substitution language for the [FXCore DSP Assembler](https://www.experimentalnoize.com/product_FXCore.php) similar to
how the C/C++ preprocessor adds macro capabilities to C and C++ language files. Before the development
of this processor, an attempt was made to leverage the C preprocessor for this purpose. Shortcomings of that
approach inspired the creation of this preprocessor specifically designed for the FXCore assembly language.

[Macro Language]()

#FXCoreMP TOON Processor

As of V1.1, the FXCoreMP project also supports an optional [Target Of Operation Notation (TOON)](TOON-Alternative-Assembler-Syntax) alternative assembler syntax.
The TOON syntax can be freely mixed with FXCore assembler syntax and can greatly increase the
readability and intuitive understanding of FXCore assembler source code. See the [TOON](TOON-Alternative-Assembler-Syntax) page for details.

[TOON Language]()