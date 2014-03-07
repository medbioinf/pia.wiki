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


## Peptide Viewer


## Protein Viewer
