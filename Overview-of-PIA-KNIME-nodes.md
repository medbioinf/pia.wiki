## General nodes

### PIACompiler
Compiles one or more search results into a PIA XML file, please see [[running PIA via KNIME|Running PIA via KNIME#wiki-compiling-search-results-into-a-pia-xml-file]]

### PIAGeneratePipelineXML
Initializes a [[parameters XML file]], please see [[running PIA via KNIME|Running PIA via KNIME#wiki-creating-a-pipeline]]

### PIAExport
Applies a pipeline to a PIA XML file and exports the data, please see [[running PIA via KNIME|Running PIA via KNIME#wiki-executing-the-pipeline-and-exporting-data]]


## PSM nodes

### PSMAddFilter
This node adds a filter on the PSM level. can be called more than once to add more filters. These filters are used for export only and not during the protein or peptide inference.

Run before: `PIAExport`

Run after: -

| parameter     | explanation
|---------------|----------------
| fileID        | filter either on the PSMSets (0) or only a given input file (1, 2, ...)
| filtername    | the short name of an [[PSM level filters]], e.g. "charge_filter", see also [[score filters]]
| comparison    | the short value of any of the [[filter comparators]], must be applicable to the filter
| value         | the comparison argument
| negate        | whether the filter should be negated (i.e. return true, if comparison returns false)


### PSMAddPreferredFDRScore


### PSMCalculateAllFDR


### PSMCalculateCombinedFDRScore


### PSMCreatePSMSets


### PSMSetAllDecoyPattern


### PSMSetAllTopidentificationsForFDR

