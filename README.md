MiniShell

A lightweight Unix-like shell developed in C that allows users to execute commands, manage processes, and interact with the operating system through a command-line interface. This project demonstrates core Operating System concepts such as process creation, command execution, and system calls.

Features
Execute Linux/Unix commands
Built-in shell commands
Process creation using fork()
Command execution using exec() family functions
Input and output redirection
Command parsing and tokenization
Error handling for invalid commands
Interactive shell prompt
Technologies Used
C Programming
Linux System Calls
GCC Compiler
Unix/Linux Environment
Project Structure
.
├── minishell.c
├── parser.c
├── parser.h
├── builtins.c
├── builtins.h
├── Makefile
└── README.md
How It Works
1. Displays a shell prompt.
2. Accepts user input.
3. Parses the entered command.
4. Creates a child process using fork().
5. Executes commands using exec().
6. Waits for process completion and returns control to the shell.
7. Continues until the user exits.
Compilation
gcc *.c -o minishell
Run
./minishell
Example
MiniShell$ ls
MiniShell$ pwd
MiniShell$ echo Hello World
MiniShell$ exit
Learning Outcomes
Process Management
System Programming
Linux System Calls
Command-Line Interface Design
Operating System Fundamentals
License

This project is licensed under the MIT License. Feel free to use, modify, and distribute it for educational and personal purposes.
