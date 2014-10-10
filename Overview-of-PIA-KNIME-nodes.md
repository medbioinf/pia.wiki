## General nodes

### PIACompiler
Compiles one or more search results into a PIA XML file, please see [[running PIA via KNIME|Running PIA via KNIME#wiki-compiling-search-results-into-a-pia-xml-file]]

### PIAGeneratePipelineXML
Initializes a [[parameters XML file]], please see [[running PIA via KNIME|Running PIA via KNIME#wiki-creating-a-pipeline]]

### PIAExecute
Applies a pipeline to a PIA XML file and exports the data, please see [[running PIA via KNIME|Running PIA via KNIME#wiki-executing-the-pipeline-and-exporting-data]]


## PSM nodes

### PSMAddFilter
This node adds a filter on the PSM level. Can be called more than once to add more filters. These filters are used for export only and not during the protein or peptide inference.

Run before: `PIAExecute`

Run after: -

| parameter     | explanation
|---------------|----------------
| fileID        | filter either on the PSMSets (0) or only a given input file (1, 2, ...)
| filtername    | the short name of a [[PSM level filters]], e.g. "charge_filter", see also [[score filters]]
| comparison    | the short value of any of the [[filter comparators]], must be applicable to the filter
| value         | the comparison argument
| negate        | whether the filter should be negated (i.e. return true, if comparison returns false)


### PSMAddPreferredFDRScore
Adds the score to the list of scores, which are used for FDR calculation. PIA uses the first applicable score in this list when calculating the FDR for a given file. If this list is empty, the default scores are chosen.

Run before: `PSMCalculateAllFDR`

Run after: -

| parameter     | explanation
|---------------|----------------
| score name    | name of the score, see [[score names]]


### PSMCalculateAllFDR
Calculates the FDR and FDR scores for all input files, using the preferred scores.

Run before: `PSMCalculateCombinedFDRScore`

Run after: `PSMAddPreferredFDRScore`, `PSMSetAllTopidentificationsForFDR`, `PSMSetAllDecoyPattern`


### PSMCalculateCombinedFDRScore
Calculates the Combined FDR Score for the PSM sets.

Run before: `PIAExecute`

Run after: `PSMCalculateAllFDR`


### PSMCreatePSMSets
This node sets whether PSM sets should be created. PSM sets should always be created, if more than one search engine was used to identify spectra and the identifications should be combined.

Run before: `PSMCalculateCombinedFDRScore`

Run after: -

| parameter      | explanation
|----------------|----------------
| create sets    | whether PSM sets should be created


### PSMSetAllDecoyPattern
Sets the regular expression for the identification of decoy accessions.

Run before: `PSMCalculateAllFDR`

Run after: -

| parameter      | explanation
|----------------|----------------
| decoy pattern  | each accession matching this regular expression is considered to be a decoy, if set to "searchengine" the internal decoys are used (this is NOT recommended)


### PSMSetAllTopidentificationsForFDR
Sets the number of top identifications per spectra used by the FDR calculation. If set to 0, all identifications returned by a search engine for a specific spectrum are used. If set to a number greater than 0, only these top identifications are used, e.g. if set to 1, only the best is used, set to 2, the two best identifications are used.

| parameter                     | explanation
|-------------------------------|----------------
| number of top identifications | number of top identifications per spectrum used


## Peptide nodes

### PeptideAddFilter
This node adds a filter on the peptide level. Can be called more than once to add more filters. These filters are used for export only and not during the protein inference.

Run before: `PIAExecute`

Run after: -

| parameter     | explanation
|---------------|----------------
| fileID        | filter either on the peptides of all files (0) or only a given input file (1, 2, ...)
| filtername    | the short name of a [[peptide level filters]], e.g. "sequence_list_filter", see also [[score filters]]
| comparison    | the short value of any of the [[filter comparators]], must be applicable to the filter
| value         | the comparison argument
| negate        | whether the filter should be negated (i.e. return true, if comparison returns false)


### PeptideConsiderModifications
Sets whether modifications should be considered to distinguish peptides. Per default only the sequence is taken into account.

| parameter              | explanation
|------------------------|----------------
| consider modifications | whether modifications should be considered for peptide inference


## Protein nodes

### ProteinAddFilter
This node adds a filter on the protein level. can be called more than once to add more filters. These filters are used for export only.

Run before: `PIAExecute`

Run after: `ProteinInfereProteins`

| parameter     | explanation
|---------------|----------------
| filtername    | the short name of a [[protein level filters]], e.g. "protein_accessions_filter", see also [[score filters]]
| comparison    | the short value of any of the [[filter comparators]], must be applicable to the filter
| value         | the comparison argument
| negate        | whether the filter should be negated (i.e. return true, if comparison returns false)


### ProteinCalculateFDR
Calculates the FDR with the given parameters. The first parameter is the decoy strategy, either accessionpattern or inherit (cautious with this). The second is the decoy regular expression.

Run before: `PIAExecute`

Run after: `ProteinInfereProteins`

| parameter      | explanation
|----------------|----------------
| decoy strategy | name of the decoy strategy, either "accessionpattern" or "inherit" (not recommended)
| decoy pattern  | the regular expression to identify the decoys


### ProteinAddInferenceFilter
Adds a filter to the protein inference filters. These filters are used during the protein inference, e.g. to filter for PSMs with FDR Scores above a certain threshold or filter out decoy hits.

Run before: `ProteinInfereProteins`

Run after: all peptide and PSM nodes

| parameter     | explanation
|---------------|----------------
| filtername    | the short name of a [[PSM|PSM level filters]], [[peptide|peptide level filters]] or [[protein|protein level filters]] level filter, e.g. "psm_score_filter_psm_combined_fdr_score", see also [[score filters]]
| comparison    | the short value of any of the [[filter comparators]], must be applicable to the filter
| value         | the comparison argument
| negate        | whether the filter should be negated (i.e. return true, if comparison returns false)


### ProteinInfereProteins
This node starts the protein inference.

Run before: `PIAExecute`

Run after: `ProteinAddInferenceFilter` and all peptide and PSM nodes

| parameter     | explanation
|---------------|----------------
| inference     | choose one of the [[inference algorithms]]
| scoring       | choose one of the [[scoring methods]]
| used score    | the base score used for protein score calculation, see [[score names]]
| used spectra  | whether only the best PSM per peptide or all should be used for protein score calculation