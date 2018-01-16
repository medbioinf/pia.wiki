The parameters XML files used for pipelined execution of PIA follow roughly the CTD (common tool description) XML schema. For each executed tool, a `<NODE>`-item is created with the name of the tool. This item contains several `<ITEM>`-tags with parameters.

Though in principle such a pipeline could be created by hand, we recommend the usage of [[KNIME|Running PIA via KNIME#wiki-creating-a-pipeline]] to create parameter XML files.

## Example pipeline

The following example explains most of the basic parameters. It could be used for an analysis of Mascot and X!Tandem results of the same MGF file(s) (`PSMCreatePSMSets` is set to yes). The FDR for all PSMs is calculated (`PSMCalculateAllFDR`), given that a decoy entry starts with an "s" (regular expression "s.*" in `PSMSetAllDecoyPattern`) and uses the Mascot ion score and the X!Tandem expectation as base scores (`PSMAddPreferredFDRScore`). Only the best identification per spectra is used (`PSMSetAllTopidentificationsForFDR` is set to 1). Afterwards the Combined FDR Scores for all PSM sets are calculated (`PSMCalculateCombinedFDRScore`). Modifications should not be considered during peptide creation (`PeptideConsiderModifications`). For the protein inference, a filter is set (`ProteinAddInferenceFilter`) allowing only PSM sets with Combined FDR Score less or equal (LEQ, for a list of all allowed parameters see [[Filter Comparators]]) 0.01 to be used. Finally, the protein inference is run (`ProteinInfereProteins`) using the [[Spectrum Extractor]], [[multiplicative scoring|Scoring methods]] and the best Combined FDR Score (on PSM level) of each peptide.

    <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
      <tool docurl="http://www.medizinisches-proteom-center.de" name="pipeline" version="0.1.23">
        <description>This file will contains a pipeline execution for PIA</description>
        <PARAMETERS>
            <NODE description="Sets whether PSM sets should be built to combine search results from different search engines / runs." name="PSMCreatePSMSets">
                <ITEM value="yes" type="string" name="create sets"/>
            </NODE>
            <NODE description="Adds the given score name to the list of preferred scores for FDR calculation." name="PSMAddPreferredFDRScore">
                <ITEM value="mascot_score" type="string" name="score name"/>
            </NODE>
            <NODE description="Adds the given score name to the list of preferred scores for FDR calculation." name="PSMAddPreferredFDRScore">
                <ITEM value="xtandem_expect" type="string" name="score name"/>
            </NODE>
            <NODE description="Sets the number of top identifications per spectrum used for all further FDR calculations, 0 meaning all identifications are used." name="PSMSetAllTopidentificationsForFDR">
                <ITEM value="1" type="string" name="number of top identifications"/>
            </NODE>
            <NODE description="Sets the regular expression used for decoy detection or if 'searchengine' is given as pattern, assumes a decoy search directly performed by the search engine." name="PSMSetAllDecoyPattern">
                <ITEM value="s.*" type="string" name="decoy pattern"/>
            </NODE>
            <NODE description="Calculates the FDR scores for all files." name="PSMCalculateAllFDR"/>
            <NODE description="Calculates the combined FDR score. The FDR scores for the single files should be calculated before." name="PSMCalculateCombinedFDRScore"/>
            <NODE description="Sets whether modifications should be considered while inferring the peptides from the PSMs. Defaults to false" name="PeptideConsiderModifications">
                <ITEM value="no" type="string" name="consider modifications"/>
            </NODE>
            <NODE description="Adds a filter used by the protein inference. A filter is added by its name, an abbreviation for the comparison, the compared value and (optional), whether the comparison should be negatede.g. &quot;AddInferenceFilter=charge_filter,EQ,2,no&quot;" name="ProteinAddInferenceFilter">
                <ITEM value="psm_score_filter_psm_combined_fdr_score" type="string" name="filtername"/>
                <ITEM value="LEQ" type="string" name="comparison"/>
                <ITEM value="0.01" type="string" name="value"/>
                <ITEM value="no" type="string" name="negate"/>
            </NODE>
            <NODE description="Inferes the proteins with the given inference method. Any inference filters should be set before this call with calls of AddInferenceFilter. The scoring method is set with the second argument. The scoring settings can be given by athird argument containing setting=value[;setting=value]* (usual settings are used_score and used_spectra)." name="ProteinInfereProteins">
                <ITEM value="inference_spectrum_extractor" type="string" name="inference"/>
                <ITEM value="scoring_multiplicative" type="string" name="scoring"/>
                <ITEM value="psm_combined_fdr_score" type="string" name="used score"/>
                <ITEM value="best" type="string" name="used spectra"/>
            </NODE>
        </PARAMETERS>
    </tool>