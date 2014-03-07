To run PIAs web interface, you need to have a running Java webserver (e.g. Tomcat 7, not tested but should also run on Glassfish). Simply deploy the pia.war on your webserver and edit the [[pia.properties]] file in PIA/config/.

To set up a webserver, please refer to the instructions given by the respective webserver and operating system.

We also provide a test installation of the web server at http://134.147.84.213:8080/pia/.

## Compiling search results into a PIA-XML file (aka "creating a project")
To start a new analysis, you need to compile the search results of one or more search engine runs. To do so, click on the "New Project" button which appears always on the top anywhere in the web interface.

The "New Project" site presents you with the opportunity to enter a name for the new compilation and lets you upload search engine files. The name of the new compilation is only used for the user and can be anything you like.

Via "Add local file" you can upload any [[supported search engine result|Supported search engine results]] file. After adding your files with the file browser click on "Upload" to start the upload process. After the upload completes, your files will be listed on the left. Here you can give each file a name for easier usage during the analysis. The type of the file will be guessed during upload. If the guessed type differs from the original type, please set it to the correct value.

If all your files are uploaded and you double checked all names and types, click on "Start compilation" to start the compilation process. This may take some time, depending on the number and complexity of PSMs in the result files. After the compilation is finished, it will appear under "Projects".

## Analysing a compilation

Under "Projects" you will be presented with a list of all compiled PIA projects on the server. Here you also have the choice to analyse your data using the [[wizard mode|Web interface - Wizard]], which will guide you through the analysis and is intended for new PIA users and basic operations, or using the [[advanced mode|Web interface - Advanced Mode]], which directly gives you all the possibilities of a PIA analysis. To start the wizard mode, simply click on "Open Project" next to the name of your project. Or click on the "Advanced mode" to bring you to the more complex mode.

Again: new users should start with the wizard mode to get a grip of PIA. It also gives you the possibility to switch to the advanced mode at any time.

* [[Wizard Mode|Web interface - Wizard]]
* [[Advanced Mode|Web interface - Advanced Mode]]

### Advanced Mode
The advanced mode lets you inspect all information and adjust all settings of a PIA analysis. This mode is, like PIA in overall, arranged in three layers, the PSMs, peptides and proteins. The "general settings" can be applied from all three levels. The "PSM Viewer" and the "Peptide Viewer" allow to either inspect the results of all files combined or just inspect a single file. Links for browsing the input files are below the switches for the viewer. 

#### General Settings
In the general settings you can select whether PSM sets should be created and whether modifications are used to discern peptides. Additionally, a listing of the values used for PSM set calculation is displayed. 

#### PSM Viewer

#### Peptide Viewer

#### Protein Viewer
