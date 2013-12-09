### Command line parameters for the EOPRunner

***
* -config `<Configuration file for the EDA>`
* -eda `<The class name of the EDA to be used>`
* -language `<Language of the dataset (DE|EN|IT)>`
* -lap `<The LAP to be used>`

* -text `<The text part of a text/hypothesis pair>`
* -hypothesis `<The hypothesis part of a text/hypothesis pair>`

* -results `<The name of the (xml formatted) results file>`

* -train `(If this option is present, perform training)`
* -trainFile `<Input file in RTE format with TE pairs for training>`
* -trainDir `<Directory for LAP-produced xmi files from training data>`

* -test `(If this option is present, perform testing)`
* -testFile `<Input file in RTE format with TE pairs for testing>`
* -testDir `<Directory for LAP-produced xmi files for test data>`

* -model `<Input model file (obtained through previous training)>`

* -output `<Directory for the run's output>`

* -score `(If present, it will compute the scores on the test data or the results file)`