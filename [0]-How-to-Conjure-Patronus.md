# Preparing to conjure Patronus

Patronus is advanced magic which is difficult to learn and might require a lot of patience. 

A good way to start would be downloading the repository to your local machine and installing required software. This version of Patronus has only been tested with Python 3.12. It may or may not work with other versions of Python.


## Installing requirements

Conjuring Patronus requires a number of Python packages which are listed in `templates/basilisk.txt`, where the package versions are known to work with Python 3.12. 

The best way is perhaps creating a Python virtual environment (named 'basilisk'!) from `templates/basilisk.txt` using Python 3.12.  


## Installing aNKflag

Patronus uses aNKflag to identify and mitigate Radio Frequency Interference (RFI) from interferometric data. If you don't intend to learn RFI flagging spells, you may choose to ignore this step.

In case you wish to use aNKflag, make sure you have GCC (GNU C Compiler) and GSL (GNU Scientific Library, specifically the development package `libgsl-dev`) installed on your computer. 

Go to the ankflag sub-directory within the Patronus directory and open a terminal. 

Run `make clean` to clear any object files.

Run `make ankflag` to compile aNKflag from the source code.

If you don't see any error messages, you're probably good to go. 



# Conjuring Patronus

Patronus is conjured by running a bash script on a terminal with a configuration file.

## The configuration file

Make a configuration (plain text) file defining the following path variables. 

`pyex'       _Python executable_.

`Pipe_Dir`   _Path to Patronus directory_. 

`parfile`    _Parameter file (without .yml)_.

`flgpar`     _Flagging parameters(without .yml)_.

`rfifile`    _List of bad frequency ranges_.

`logfile`    _Log file to write messages_. 


## Running the bash script


