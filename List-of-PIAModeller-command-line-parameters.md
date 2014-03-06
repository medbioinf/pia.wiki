PIAModeller (or just the pia.jar) is usually called to execute an analysis and export using a compiled PIA-XML file and a given pipeline XML. In fact, the command line also supports the execution of a complete analysis and export by executing just one command and the creation of pipeline files. But as this is rather tedious and involves rather long commands, this usage is discouraged.

Another way to easily construct a pipeline XML instead of using the command line is the usage of PIA's [[KNIME|Running PIA via KNIME]] nodes.

## analysis parameters
Here the basic parameters for an analysis with a given parameter XML file are listed.
### -infile _filename_
Path to the used PIA-XML file.

### -paramFile _filename_
Path to the parameter XML file, which should be executed, created or extended.

### -execute
Execute the parameter file given by paramFile. This is the default and does not need to be stated.


## export parameters
These are the parameters for exporting the results of an analysis. The export can be executed on several different levels and succeeds all other analysis steps.

### -psmExport _outfile_ _format_ [_fileID_ _spectralCount_]
Exports the analysis on the PSM level. Only used in combination with infile and paramFile, which should be executed before exporting.
The file will be written to _outfile_ in the format specified by _format_, valid formats are CSV, mzTab and mzIdentML.
The _fileID_ specifies, whether the overview (0, default) or the PSMs of only one input file should be exported.
If a CSV export is called with _spectralCount_ set to "yes", the export will be in a spectral count friendly format, i.e. each accession of a PSM will be exported into a separate column.

### -peptideExport _outfile_ _format_ [_fileID_ _exportPSMs_ _exportPSMSets_ _oneAccessionPerLine_]
Exports the analysis on the peptide level. Only used in combination with infile and paramFile, which should be executed before exporting.
The file will be written to _outfile_ in the format specified by _format_, the only valid format is CSV.
The _fileID_ specifies, whether the overview (0, default) or the peptides of only one input file should be exported.
Setting _exportPSMs_ or _exportPSMSets_ to "yes" (default "no") allows to also export the PSMs and PSMSets of the peptides.
Setting _oneAccessionPerLine_ to "yes" writes for each accession the whole information into one row.

### -proteinExport _outfile_ _format_ [_exportPSMs_ _exportPSMSets_ _exportPeptides_ _oneAccessionPerLine_]
Exports the analysis on the protein level. Only used in combination with infile and paramFile, which should be executed before exporting.
The file will be written to _outfile_ in the format specified by _format_, valid formats are CSV, mzTab and mzIdentML.
Exporting into CSV and setting _exportPSMs_, _exportPSMSets_ or _exportPeptides_ to "yes" (default "no") allows to also export the PSM, PSMSet or peptide information of the proteins.
Setting _oneAccessionPerLine_ to "yes" writes for each accession the whole information into one row.

## pipeline construction parameters (manual usage discouraged)
These parameters are used to initialize and enhance a pipeline given in its XML format. These parameters are mainly used to build a pipeline via KNIME and not intended to be called on the command line by a user.

### -paramFile _filename_
see under "analysis parameters"

### -paramOutFile _filename_
Path to the parameter file, which will contain the newly added execution. Only used in combination with append. If not given, the paramFile will be overwritten.

### -init _name_
Initialize the parameter file given by paramFile, giving the pipeline the specified name.

### -append _argument1_ [_argument2_,...]
All free arguments together are appended as one command to the param file. The first argument specifies the command with prefix (e.g. psm_add_filter), all following arguments are passed to the execution of the command.


## advanced analysis parameters (manual usage discouraged)
### -psm _commands_
commands to be executed on the PSM level, separated by colons. If params are given to the  command, they follow an = and are separated by commata (e.g. command=param1,param2...).

### -peptide _commands_
commands to be executed on the peptide level, separated by colons. If params are given to the  command, they follow an = and are separated by commata (e.g. command=param1,param2...).

### -protein _commands_
commands to be executed on the protein level, separated by colons. If params are given to the  command, they follow an = and are separated by commata (e.g. command=param1,param2...).