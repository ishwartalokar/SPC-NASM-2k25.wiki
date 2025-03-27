# Software Comprehension using NASM Codebase
## 📌 Let's begins

NASM (Netwide Assembler) is an open-source assembler for x86 and x86-64 architectures. It is widely used for writing low-level assembly programs, working with operating system kernels, and interfacing with C and other languages.

🚀 Basically the execution begin with main function which is invoke in 'nasm.c' file.

Some basic idea where the execution flow derived as follows:
main()[nasm.c] -> assemble_file() -> parse_line(),forward_refs(),process_insn();

The assemble_file() started actual working of NASM where parse_line function parsing each line and deal with the symbol table.