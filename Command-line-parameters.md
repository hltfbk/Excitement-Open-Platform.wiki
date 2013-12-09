### Command line parameters for the EOPRunner
***
**Set-up**
* -config `<Configuration file for the EDA>`
   
Almost all parameters can be passed to the EOPRunner through the configuration file: the language, the LAP, the EDA, the training and testing directories, the model for training. The values provided through the command line have precedence over the values specified in the configuration file.

* -eda `<The class name of the EDA to be used>`
* -language `<Language of the dataset (DE|EN|IT)>`
* -lap `<The LAP to be used>`


**For training**
* -train `(If this option is present, perform training)`
* -trainFile `<Input file in RTE format with TE pairs for training>`
* -trainDir `<Directory for LAP-produced xmi files from training data>`

If -trainFile and -trainDir are present without the -train option, then the EOPRunner will preprocess the _trainFile_ and write the xmi files to _trainDir_ (with the LAP specified in the configuration file, or the _lap_ and _language_ given through the command line.

**Testing**
* -test `(If this option is present, perform testing)`
* -testFile `<Input file in RTE format with TE pairs for testing>`
* -testDir `<Directory for LAP-produced xmi files for test data>`

* -text `<The text part of a text/hypothesis pair>`
* -hypothesis `<The hypothesis part of a text/hypothesis pair>`

* -results `<The name of the (xml formatted) results file>`




* -model `<Input model file (obtained through previous training)>`

* -output `<Directory for the run's output>`

* -score `(If present, it will compute the scores on the test data or the results file)`