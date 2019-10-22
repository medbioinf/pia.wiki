PIA can automatically calculate the false discovery rate for PSM, peptide and protein level. For this, it is recommended that the spectra were identified using a merged target-decoy database or that the results of separate target and decoy identifications are merged before provided to PIA. While the internal decoy approach provided by search engines like Mascot or Proteome Discoverer is supported, an approach with a handcrafted target-decoy database is recommended.

## Peptide spectrum matches (PSMs)
For the PSM level FDR calculation, first a search engine (or pre-processing) score or probability needs to be provided. Furthermore, an accession pattern for the decoys needs to be given (unless the search engine internal approach is used, which needs to be selected if appropriate).

Based on the selected score/probabilty and the decoy pattern, the list of PSMs is first sorted and traversed in descending order, starting with the highest scoring PSM. The FDR is calculated by the formula: nrDecoys_i / nrTargets_i up to each PSM index i. The index assures, that if several PSMs have the same score/probability, all of these get the same FDR assigned.

Additionally to the FDR, also the FDR q-value is calculated for each index, which is the lowest possible FDR value in the score sorted list of PSMs at or after the given index.

Finally, to smoothe the FDR distribution and combine results of several search engines or MS runs, the FDR Score and combined FDR score (Jones et al 2009, Proteomics, PMID: 19253293) can be calculated. In brief, for the FDR score an average FDR Score which is interpolated between search engine scores is calculated. For the combined FDR score, the n-th root of spectrum matches from n different search engine results for the same spectrum is used as basis for a merged FDR clculation.

## Peptides


## Proteins