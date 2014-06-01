== System Requirements ==
BIUTEE requires the items specified as EOP's [[Detailed-manual-for-novice-users#supported-platforms|Supported Platforms]] and [[Detailed-manual-for-novice-users#prerequisites|Prerequisites]], and additionally:
* '''Memory:''' At least 5 GB RAM
* '''Disk Space:''' At least 20 GB free

== How to Download and Build BIUTEE ==
# Follow the corresponding steps in EOP's [[detailed manual (How to Donwload and Build the EOP) | https://github.com/hltfbk/Excitement-Open-Platform/wiki/Detailed-manual-for-novice-users#wiki-How_to_Donwload_and_Build_the_EOP]]. In this guide, the local folder where the EOP source code was extracted to will be referred to as <tt>$EOP</tt>.
# Download the zip file of '''EOP-resources''' as well, as explained in that "detailed manual". After extracting the zip file, you will find a folder named "BIUTEE_Environment" within it. In this guide, this folder will be referred to as <tt>$BIUTEE</tt>.
# ''Linux only:'' Make sure the file <tt>$BIUTEE/third-party/nagel_sentence_splitter/linux_64/tokenizer</tt> is in your system's path. For example, by copying it to <tt>/usr/bin</tt>.
# In order to use BIUTEE in the [[Eclipse IDE|http://www.eclipse.org]], import the code as Maven projects.

Downloading and installing DB-based resources is specified [[BIUTEE#db-based-knowledge-resources|here]].
