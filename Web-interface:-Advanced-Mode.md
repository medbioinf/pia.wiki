To get used to PIA, we recommend to have a look at the [[wizard mode|Web interface: Wizard]] first and read through the Wiki page, before using the advanced mode.

## General Controls
The advanced mode lets you inspect all information and adjust all settings of a PIA analysis. This mode is, like PIA in overall, arranged in three layers, the PSMs, peptides and proteins.

### General Settings
In the general settings you can select whether PSM sets should be created and whether modifications are used to discern peptides. Additionally, a listing of the values used for PSM set calculation is displayed. 

### Switching between viewers
To switch between the viewers ("PSM Viewer", "Peptide Viewer", "Protein Viewer"), use the respective link.

![Links to switch between the viewers](viewer_switch.png)

### Viewing specific input file data
The "PSM Viewer" and the "Peptide Viewer" allow to either inspect the results of all files combined or just inspect a single file's data. To switch between the overview or all files, use the links below the viewer switch.

![Links to switch between the files](file_switch.png)

### List Controls
In each list (PSM sets, peptides and proteins) you can click on the plus icon ![plus icon](plus_icon.png) to get information about the PSMs, PSM sets or peptides respectively, which create the item in the list. The minus always hides this information again.

For each accession/protein there might be some more descriptive information available, which will be shown when clicking on the plus icon next to it.

The tree icon ![tree icon](tree_icon.png) shows the selected item in the PIA tree, which was build during the compilation of the PIA XML file. This visualizes the connections between spectra, PSMs, peptides and proteins.

To show the sub-proteins of a protein, i.e. proteins which are not reported, because they consist of a sub-set of PSMs or spectra of a reported protein, you can click on this icon: ![subgroup icon](subgroup_icon.png)

### List Sorting
If the header of a column is bold and has an arrow symbol next to it, it can be used for sorting of the results. To sort using data of a column, click on the header. To reverse the sorting, click the header again, and to remove this sorting, click once more. The "Sorting order" field gives you an overview of the currently active settings.

### Filters
Each list can be filtered by a different set of filters. To add a filter, choose a filter in the "Filter" field at the "New Filter", choose a [[comparison operator|Filter Comparators]], enter an argument and press `Add Filter`. You can combine as many filters as you like, all of them are combined using logical AND. Checking the "not" will invert the effect of the filter.

### Exporting data
Each level of data allows to export the data into different formats (not each format is allowed for each level), which can be found in the `Advanced` menu of each view. The exporters also allow different further settings, which are mostly self explaining. Filter export means, that the export will be filtered, using the currently set filters of the view.

### Ranking data
You can rank the reported items in each list using a selected score. The ranking can also be found in the `Advanced` menu. After ranking, you can also filter the data using a rank threshold. But also the ranking can be applied after the filtering.


## PSM Viewer

The "PSM Viewer" allows inspection of all PSMs for each file. If the creation of PSM sets is activated (as it is by default), the overview shows PSM combined into PSM sets. A PSM set combines all PSMs of the same spectrum but found in different searches, thus it should be used when combining results of multiple search engines. The combination is performed on a set of features of each PSM. Which actually are used can be seen in the general settings.

For each input file it is possible to estimate an FDR (False Discovery Rate) on different settings. The FDR field can be found in the `Advanced` menu. For an explanation of most settings, please refer to the [[wizard mode|Web-interface: Wizard#wiki-step-15-calculate-psm-fdr]. The setting of the FDR threshold is only used to give you some statistics like the number of FDR good PSMs (# FDR good PSMs), but not to filter anything yet. Additionally a plot of the PPM mass shift is drawn, using only target spectra below the given threshold.

![FDR calculation field](fdr_calculation.png)

The overview does not give an FDR calulation field, but allows to calculate the Combined FDR Score, a score for combining search results from different search engines.


## Peptide Viewer
In the Peptide Viewer, the PSMs are combined to peptides. With default settings, modifications do not distuingish peptides, but this setting can be changed in the general settings.

The exports of this view can also easily be used to perform a spectral counting of each peptide, probably filtered for an (Combined) FDR Score threshold, as they report the number of used spectra for each peptide.


## Protein Viewer

In the "Protein Viewer" you can select an [[inference algorithm|Inference Algorithms]] and apply filters for the protein inference. Anly PSMs, PSM sets and peptides which satisfy these filters will be allowed for the inference. To apply the protein inference click on 'apply inference', make sure the scoring method is set correctly.

![Inference Algorithm and filters](inference_method.png)

You also need to select an appropriate [[scoring method|Scoring Methods]] for the used base score before applying the protein inference. Make sure not to use additive scoring with e-values, also multiplicative scoring with scores like the "Mascot Ion Score" would give weird results...

![Scoring method](scoring_method.png)

The currently applied set of inference algorithm, inference filters and scoring method is displayed in the "Current settings" field.

The list of proteins displays the seqeunce coverage of the protein (next to the accession, cov. X%), if sequence information of the protein is available. Clicking on this will give you a more comprehensive overview.