## Build the compiler
Once you have cloned this repository on your machine, you can compile all manually with `javac` and `jar` commands or build it using `ant` (you should have Apache Ant installed) in this manner:

    ant compile jar

obtaining so the `Meucci.jar` executable. You need at least JDK 8 for compiling it, it works for Windows, Linux and MacOS systems.

## Synopsis and use of compiler
java -jar Meucci.jar *options* *sources...*

where *sources* are list of source files, that must have `.x` extension on all systems, to be compiled, and *options* one or more of these options you want to use during compilation:

* `-p` Don't compile, only generate header files;
* `-a` Generate assembly files without assemble them;
* `-c` Stop execution before linking object files.

🔴 N. b. Currently this compile works only on Linux systems and require `nasm` assembler and `ld` linker to work properly. 🔴  
