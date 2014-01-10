PIAModeller (or just the pia.jar) is usually called to fulfill an analysis and export using a compiled PIA-XML file and a given pipeline XML or to initialize a pipeline XML or append a command to an existing pipeline. In fact, the command line also supports the execution of a complete analysis and export by executing just one command, but as this is rather tedious and involves rather long commands, this usage is discouraged.

Another way to easily construct a pipeline XML instead of using the command line is the usage of PIA's [[KNIME|Running PIA via KNIME]] nodes.

## analysis parameters
Here the basic parameters for an analysis with a given parameter XML file are listed.
### infile
Path to the used PIA-XML file.

### paramFile
path to the parameter XML file, which should be executed, created or extended.


## export parameters
These are the parameters for exporting the results of an analysis. The export can be executed on several different levels and succeeds all other analysis steps.


## pipeline construction parameters
These parameters are used to initialize and enhance a pipeline given in its XML format.

### paramFile
see under "analysis parameters"


## advanced analysis parameters (usage discouraged)
### psm
commands to be executed on the PSM level, separated by colons. If params are given to the  command, they follow an = and are separated by commata (e.g. command=param1,param2...).

### peptide
commands to be executed on the peptide level, separated by colons. If params are given to the  command, they follow an = and are separated by commata (e.g. command=param1,param2...).

### protein
commands to be executed on the protein level, separated by colons. If params are given to the  command, they follow an = and are separated by commata (e.g. command=param1,param2...).
