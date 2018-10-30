## Syntax
`spasm [-T] [-L] [-O] [-C] [-S] [-I dir] [-A] [-D] [-N] [-V] InputFile [OutputFile]`

### Arguments
SPASM has a large number of switches to determine how to assemble your file. With one exception (-V) the switches can come in any order, and can be before or after the input and output file. The input file is the file you wish to assemble. The output file is the file you want to put your assembled code in. If it is omitted SPASM will assemble the file and place the output in a file with the same name and the extension `.bin`.

## Extensions
The extension on your output file determines the linking done by SPASM. An unknown or .bin extension indicates no linking is to be done and straight binary is outputted. Possible extensions are:
* `.8xp`
Links for the TI-83 Plus (SE) and TI-84 Plus (SE). Output is a program.
* `.8xk`
Links for the TI-83 Plus (SE) and TI-84 Plus (SE). Output is a signed application in intel hex format.
* `.rom`
Outputs a binary file but pads to 512KB so it can be loaded as an 83 Plus ROM file.
* `.hex`
Outputs an intel hex file.
* `.86p` or `.86s`
Links for the TI 86. Output is a program or a string.
* `.85p` or `.85s`
Links for the TI-85. Output is a program or a string.
* `.82p`
Links for the TI-82. Output is a program.
* `.83p`
Links for the TI-83. Output is a program.

### Switches
_All switches are optional._

* `-T`
This is used to specify that SPASM should output a listing file. Listing files map lines of the source code you've inputted, to binary that SPASM has assembled them to. This is useful to look at how SPASM interpreted lines of assembly, and ensure the outputted code is how you intended. The list file will be named after your input file, with the extension changed to .lst

* `-L`
This is used to specify that SPASM should output a label file. Label files are just a listing of what label mapped to what address, one label per line. The label file will be named after your input file, with the extension changed to .lab. You may load these label files into Wabbitemu and use them in the debugger.

* `-O`
This switch indicates that no output file should be generated. Internally SPASM does this by not running pass two, which means label references are not resolved. This means that if there are no errors, then your code is syntactically correct, but may contain forward references or missing labels. This is often used in conjunction with -C and -V.

* `-C`
This switch puts SPASM in code counter mode. SPASM keeps track of the minimum and maximum amount of time and size of  each instruction costs and adds them as a running total. The times and size will be outputted to the commandline. Typically this is only useful for small routines, and works well with -V.

`* `-S
This switch puts SPASM in stats mode. SPASM will keep track of different statistics. The statistics will be outputted to the command line. 

* `-I dir`
This indicates that you want to include a directory to help resolved external files. You can have multiple include directories using multiple -Is or by separating directories with a semi colon. Directories with spaces must be either be escaped, or uses quotes.

* `-A`
This switch indicates SPASM should treat labels as case sensitive. By default SPASM is case insensitive.

* `-D`
This is used to include command line defines, same as the #define preprocessor. -D can either be a name or a name and a value.

* `-N`
Stops spasm from outputting any colors to the command line.

* `-V`
This switch is used avoid using an input file and whatever input you have will be specified on the command line. This is useful if you want to do quick syntax checks, or wish to automate SPASM via an external program but don't want to write a file to disk. -V assumes that whatever comes after it is input, so it should always be the very last switch.
