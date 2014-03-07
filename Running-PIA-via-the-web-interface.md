To run PIAs web interface, you need to have a running Java webserver (e.g. Tomcat 7, not tested but should also run on Glassfish). Simply deploy the pia.war on your webserver and edit the [[pia.properties]] file in PIA/config/.

To set up a webserver, please refer to the instructions given by the respective webserver and operating system.

We also provide a test installation of the web server at http://134.147.84.213:8080/pia/.

## Compiling search results into a PIA-XML file (aka "creating a project")
To start a new analysis, you need to compile the search results of one or more search engine runs. To do so, click on the "New Project" button which appears always on the top anywhere in the web interface.

The "New Project" site presents you with the opportunity to enter a name for the new compilation and lets you upload search engine files. The name of the new compilation is only used for the user and can be anything you like.

Via "Add local file" you can upload any [[supported search engine result|Supported search engine results]] file. After adding your files with the file browser click on "Upload" to start the upload process. After the upload completes, your files will be listed on the left. Here you can give each file a name for easier usage during the analysis. The type of the file will be guessed during upload. If the guessed type differs from the original type, please set it to the correct value.

If all your files are uploaded and you double checked all names and types, click on "Start compilation" to start the compilation process. This may take some time, depending on the number and complexity of PSMs in the result files. After the compilation is finished, it will appear under "Projects".

## Analysing a compilation
Under "Projects" you will be presented with a list of all compiled PIA projects on the server. Here you also have the choice to analyse your data using the wizard mode, which will guide you through the analysis and is intended for new PIA users and basic operations, or using the advanced mode, which directly gives you all the possibilities of a PIA analysis. To start the wizard mode, simply click on "Open Project" next to the name of your project. Or click on the "Advanced mode" to bring you to the more complex mode.

Again: new users should start with the wizard mode to get a grip of PIA. It also gives you the possibility to switch to the advanced mode at any time.

### The Wizard
The wizard guides you through an analysis by recommending settings and executing default actions. The wizard is arranged in separate steps which roughly correspond to the three layers of a PIA analysis (PSMs, peptides and proteins) and some additional review steps. At the current state, PIA assumes for FDR estimation that the spectrum identifications were performed against a concatenated database containing targets and any kind of decoys (shuffled, reversed, random ...). An automatically generated decoy database (as e.g. by a Mascot search) is also ok, if the decoy identifications are included into the result file. If you don't need FDR estimation, because of any prior validation, you don't need to bother with the decoys.

#### Step 1/5: calculate PSM FDR
Between this step and the next the PSM FDR is calculated. It is possible to discard identifications which are below a certain quality threshold, whose value can be set with the "FDR threshold". Additionally, it can be set whether PIA should create PSM sets. These sets are used to combine the spectra identifications from different search engines for the same spectra. If you want to combine the results of different MS runs, you can deactivate the PSM creation.

PIA uses a basic q-value and the FDR score as described in [[this|http://dx.doi.org/10.1002/pmic.200800473]] article. The settings for FDR estimation can either be set for all input files of the compilation at once or for each file separately.

The first setting is the way, how PIA should discern decoy results from targets. A common way is to attach a prefix or suffix to the database accession (eg. "rev\_"). If you have something like this, use the "accession pattern" setting and configure the "Decoy pattern" accordingly. The pattern is a basic regular expression, so if you use a prefix like "rev\_" for your decoys, just type in "rev\_.\*". (Do not forget the ".\*" meaning everything afterwards. If you have a suffix like "\_DECOY" you should use ".\*\_DECOY" instead as decoy pattern.)

Some search engines allow an automatic decoy database search. If you searched with this option and PIA detected the corresponding decoy identifications, select the "by searchengine" option.

As some search engines do not only report the best, but also all or some other identifications for a spectrum, the option "used identifications" allows you to select either only the top identification for a spectrum (if more than one identification has the best score, then all with the best score are used) or use all identifications. If only the best identifications are used, all other PSMs will not get a valid FDR score and are therefore neglected in further steps.

The "main" score of the used search engines will be preselected by PIA for the base score for FDR estimation. If you want any other score or PIA did not now the score (yet), you can shoose any score to be preferred. PIA will use the top most valid score for FDR estimation for each input file.

#### Step 2/5: Review PSM data
This step lets you review the PSM data and especially the FDR estimation. For this, you are presented with some basic numbers, a histogram displaying the distribution of the divergence between theoretical and measured peptide masses and a pie chart, showing you the distribution of the number of identifications per PSM set. If the FDR was calculated, the PPM histogram and the pie chart are calculated using the PSMs below the prior set FDR threshold only.

#### Step 3/5: Peptides
In this step you can choose, whether peptides should be discerned by their modifications or not. This is usually turned off, as at the moment there are few databases containing modification site information for proteins.

Additionally to this parameter, you are presented with similar numbers as in the PSM overview and a pie chart for each run and the overview, showing the distribution of identifications per peptide.

#### Step 4/5: Protein Inference
This step lets you review your settings so far and choose the [[protein inference method|Protein Inference Methods]]. Additionally to the method, you can also choose, which score the inference method should use as base score. If the (Combined) FDR Score was calculated, usually this should be used. Using the (Combined) FDR Score also adds an inference filter, which allows only PSMs beneath the prior set FDR threshold.

#### Step 5/5: Review Proteins
After the inference is completed (this may take a moment), you are presented with a list of proteins. For a more thorough inspection of the data and export into a standard format, you should switch to the advanced mode.

### Advanced Mode
The advanced mode lets you inspect all information and adjust all settings of a PIA analysis. This mode is, like PIA in overall, arranged in three layers, the PSMs, peptides and proteins. The "general settings" can be applied from all three levels. The "PSM Viewer" and the "Peptide Viewer" allow to either inspect the results of all files combined or just inspect a single file. Links for browsing the input files are below the switches for the viewer. 

#### General Settings
In the general settings you can select whether PSM sets should be created and whether modifications are used to discern peptides. Additionally, a listing of the values used for PSM set calculation is displayed. 

#### PSM Viewer

#### Peptide Viewer

#### Protein Viewer
