# `code` Command

## What does it do
Runs arbitrary code

## Description
Using the API from the [JDoodle online compiler](https://www.jdoodle.com), this command executes arbitrary code in a number of different languages. The command then returns the print out for the code, as well as its execution time and memory usage. 65 languages are supported, listed below.

### Code formatting
The command recognizes the first (or only) block of code enclosed in Discord's multi-line code markdown formatting. This format requires three opening backticks (\`), followed immediately (no spaces!) by the name of language identifier (the list of language identifiers is available from the `-lang` subcommand). There should then immediately be a return, followed by the code. The code block will then be closed by another three backticks. See the "Examples" for a demonstration

### Execution limits
Remote execution will time out after 5 seconds and does not support external libraries or access to the internet.

### Common supported languages
* C (GCC 8.1.0)
* CLISP (GNU CLISP 2.49.93 - GNU 8.1.0)
* C++ (GCC 8.1.0)
* C++ 14 (GCC 8.1.0)
* C# (mono 5.10.1)
* Hasell (ghc 8.2.2)
* Java 10.0.1
* Kotlin 1.2.40 (JRE 10.0.1)
* Lua 5.3.4
* NodeJS 10.1.0
* Objective C (GCC 8.1.0)
* Pascal (fpc-3.0.4)
* Perl 5.26.2
* PHP 7.2.5
* Python 2.7.15
* Python 3.6.5
* GO Lang 1.10.2
* Scala 2.12.5
* Scheme (Gauche 0.9.4)
* SQLite 3.23.1
* Swift 4.1
* R Language 3.5.0
* Ruby 2.5.1p57
* RUST 1.25.0
### Other supported languages
* Ada (GNATMAKE 8.1.0)
* Assembler - GCC (GCC 8.1.0)
* Assembler - NASM 2.13.03
* Bash shell 4.4.19
* BC 1.07.1
* Brainfuck (bfc-0.1)
* C-99 (GCC 8.1.0)
* Clojure 1.9.0
* COBOL (GNU COBOL 2.2.0)
* CoffeeScript 2.3.0
* D (DMD64 D Compiler v2.071.1)
* Dart 1.24.3
* Elixir 1.6.4
* F# 4.1
* Factor 8.29
* Falcon 0.9.6.8 (Chimera)
* Fantom 1.0.69
* Forth (gforth 0.7.3)
* Fortran (GNU 8.1.0)
* FREE BASIC 1.05.0
* Groovy 2.4.15 (JVM 10.0.1)
* Hack (HipHop VM 3.13.0)
* Icon 9.4.3
* Intercal 0.30
* LOLCODE 0.10.5
* Nemerle 1.2.0.507
* Nim 0.18.0
* Ocaml 4.03.0
* Octave (GNU 4.4.0)
* OZ Mozart 2.0.0 (OZ 3)
* Picolist 18.5.11
* Pike v8.0
* Prolog (GNU Prolog 1.4.4)
* SmallTalk (GNU SmallTalk 3.2.92)
* Racket 6.12
* Rhino JS 1.7.7.1
* TCL 8.6.8
* Unlambda 0.1.3
* VB.Net (mono 5.10.1)
* VERILOG 10.2
* Whitespace 0.3

## Subcommands
* `-help` - Shows the help embed for the command
* `-full` - Shows the full list of supported languages
* `-lang` - Shows the abridged list of common languages supported

## Aliases
code, Code, program, exe, swift, python, java, cpp, brainfuck, golang, ide, IDE, cobol, pascal, fortran, vbn, scala, bash, php, perl, cpp14, c, csharp, lua, rust

## Dependencies
* **aiohttp library** - Needed for JDoodle API call

## Related methods
* `dictToEmbed()` - Creates the help embed
* `get_JSON_with_POST()` - Used to query JDoodle API
* `stripCommand()` - Used for parsing subcommands
* `trimToLength()` - Keeps code printouts from exceeding length limit

## Examples
* `!code ```python`  
`print("This is a demonstration")`  
` ``` `  
This will execute the code `print("This is a demonstration")` using the language Python 3.6.5.
* `!code -full` - Prints out the full list of languages
* `!code -lang` - Prints out the abridged list (24) of the most common languages