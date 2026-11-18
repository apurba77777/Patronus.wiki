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



***


# Conjuring Patronus

Patronus is conjured by running a bash script on a terminal with a configuration file.

## The configuration file

Make a configuration (plain text) file defining the following path variables. Perhaps providing full paths will lead to less confusions.  

1. `pyex`       : _Python executable_. Preferably the `python3.12` executable in the `basilisk` virtual environment.

2. `Pipe_Dir`   : _Path to Patronus directory_. 

3. `parfile`    : _Parameter file (without .yml)_. YAML file containing data reduction parameters. Details are provided later in this wiki.

4. `flgpar`     : _Flagging parameters(without .yml)_. YAML file containing flagging parameters. Details are provided later in this wiki.

5. `rfifile`    : _List of bad frequency ranges_. Text file containing a list of frequency ranges known to be affected by RFI.

6. `logfile`    : _Log file to write messages_. A text file where messages will be written.

Save the configuration file with an extension `.con`. 

A Sample configuration file can be found in the `templates` sub-directory along with samples of `parfile`, `flgpar` and `rfifile`. Details of these parameter files are given later in this wiki.


It might be useful to define an environmental variable $PATRONUSPATH in your .bashrc file and add it to the $PATH variable. 

## Running the bash script

Make the bash script `conjure.sh` executable and run 

`conjure.sh -c [config file] -s [spells/charms] [additional options]`

where `[config file]` is the configuration file without the extension `.con`. 

To see basic instructions, run

`conjure.sh -c [config file] --help`

which should show the following options on terminal. 

`-c / --conf [C]`: where `[C]` is the configuration file (without `.con`).

`-s / --spell [S]`: where `[S]` is the spell/charm. These are described later in this wiki.

`-i / --imnew [I]`: where `[I]` is the name extension of the (new) image (only relevant for imaging).

`-j / --imold [I]`: where `[I]` is the name extension of the old image (only relevant for comparing images).

`-p / --pcal`: to force phase only calibration (only relevant for self-calibration).

`--save`: to save model in model column (only relevant for imaging).

`--interactive`: to enable interactive source masking (only relevant for imaging).

`--obliviate`: to clear existing files if required

`--flagrate`: to write terminal messages to `logfile` defined in the configuration file (as well as terminal)


## Testing installation

The Patronus installation can be tested at this stage using the sample parameter files. Provide paths to the sample parameter files in the configuration file and edit `parfile` to provide a valid path in `WorkDir`. 

Try the Patronus charm using

`conjure.sh -c [config file] -s expecto_patronum`.

If _you see your Patronus on the terminal_, your installation is _probably working_.

