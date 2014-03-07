The wizard guides you through an analysis by recommending settings and executing default actions. The wizard is arranged in separate steps which roughly correspond to the three layers of a PIA analysis (PSMs, peptides and proteins) and some additional review steps. At the current state, PIA assumes for FDR estimation that the spectrum identifications were performed against a concatenated database containing targets and any kind of decoys (shuffled, reversed, random ...). An automatically generated decoy database (as e.g. by a Mascot search) is also ok, if the decoy identifications are included into the result file. If you don't need FDR estimation, because of any prior validation, you don't need to bother with the decoys.

## Step 1/5: calculate PSM FDR
Between this step and the next the PSM FDR is calculated. It is possible to discard identifications which are below a certain quality threshold, whose value can be set with the "FDR threshold". Additionally, it can be set whether PIA should create PSM sets. These sets are used to combine the spectra identifications from different search engines for the same spectra. If you want to combine the results of different MS runs, you can deactivate the PSM creation.

PIA uses a basic q-value and the FDR score as described in [[this|http://dx.doi.org/10.1002/pmic.200800473]] article. The settings for FDR estimation can either be set for all input files of the compilation at once or for each file separately.

The first setting is the way, how PIA should discern decoy results from targets. A common way is to attach a prefix or suffix to the database accession (eg. "rev\_"). If you have something like this, use the "accession pattern" setting and configure the "Decoy pattern" accordingly. The pattern is a basic regular expression, so if you use a prefix like "rev\_" for your decoys, just type in "rev\_.\*". (Do not forget the ".\*" meaning everything afterwards. If you have a suffix like "\_DECOY" you should use ".\*\_DECOY" instead as decoy pattern.)

Some search engines allow an automatic decoy database search. If you searched with this option and PIA detected the corresponding decoy identifications, select the "by searchengine" option.

As some search engines do not only report the best, but also all or some other identifications for a spectrum, the option "used identifications" allows you to select either only the top identification for a spectrum (if more than one identification has the best score, then all with the best score are used) or use all identifications. If only the best identifications are used, all other PSMs will not get a valid FDR score and are therefore neglected in further steps.

The "main" score of the used search engines will be preselected by PIA for the base score for FDR estimation. If you want any other score or PIA did not now the score (yet), you can shoose any score to be preferred. PIA will use the top most valid score for FDR estimation for each input file.

## Step 2/5: Review PSM data
This step lets you review the PSM data and especially the FDR estimation. For this, you are presented with some basic numbers, a histogram displaying the distribution of the divergence between theoretical and measured peptide masses and a pie chart, showing you the distribution of the number of identifications per PSM set. If the FDR was calculated, the PPM histogram and the pie chart are calculated using the PSMs below the prior set FDR threshold only.

## Step 3/5: Peptides
In this step you can choose, whether peptides should be discerned by their modifications or not. This is usually turned off, as at the moment there are few databases containing modification site information for proteins.

Additionally to this parameter, you are presented with similar numbers as in the PSM overview and a pie chart for each run and the overview, showing the distribution of identifications per peptide.

## Step 4/5: Protein Inference
This step lets you review your settings so far and choose the [[protein inference algorithm|Inference Algorithms]]. Additionally to the algorithm, you can also choose, which score the inference method should use as base score. If the (Combined) FDR Score was calculated, usually this should be used. Using the (Combined) FDR Score also adds an inference filter, which allows only PSMs beneath the prior set FDR threshold.

## Step 5/5: Review Proteins
After the inference is completed (this may take a moment), you are presented with a list of proteins. For a more thorough inspection of the data and export into a standard format, you should switch to the advanced mode.
