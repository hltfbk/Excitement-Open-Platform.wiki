There are  a number of annotated data sets you can use with the EOP. Some of them are distributed as part of the EOP itself (e.g., RTE-3 English data set), while others have to be downloaded separately due to their restrictive licence. All the data sets are distributed in RTE-3 style format that is fully compatible with the EOP, i.e.
```
<?xml version="1.0" encoding="UTF-8"?>
<entailment-corpus lang="EN">
  <pair id="1" entailment="ENTAILMENT" task="IE" >
    <t>The sale was made to pay Yukos' US$ 27.5 billion tax bill, Yuganskneftegaz was originally sold for US$ 9.4 billion to a little known company Baikalfinansgroup which was later bought by the Russian state-owned oil company Rosneft .</t>
    <h>Baikalfinansgroup was sold to Rosneft.</h>
  </pair>
  ................
  ................
  <pair id="800" entailment="ENTAILMENT" task="SUM" >
    <t>US Steel could even have a technical advantage over Nucor since one new method of steel making it is considering, thin strip casting, may produce higher quality steel than the Nucor thin slab technique.</t>
    <h>US Steel may invest in strip casting.</h>
  </pair>
</entailment-corpus>
```

#### Data Sets distributed with the EOP

* RTE-3 for English, German and Italian
* RTE-3 for Bulgarian (thanks to Iliana Simova and the BulTreeBank team)


#### Data Sets that have to be downloaded separately 

**The EXCITEMENT  data sets** (Kotlerman et al, forthcoming) contain negative feedbacks from customers where they state reasons for dissatisfaction with a given company. The data sets are available for English and Italian. For each language, the release is composed of 4 data sets, structured along the two orthogonal dimensions of balanced-unbalanced and mixed-pure. Balanced-unbalanced refers to the fact that the data set contains a comparable number of positive and negative examples (balanced) or not (unbalanced), while mixed-pure regards the possibility to have the T-H pairs of a specific topic equally distributed between training and test set (mixed) or only in train or in test (i.e., pure). The link to the data sets will be available in days.

**SICK** (Marelli et al, 2014) is the data set that was used at [SemEval-2014](http://alt.qcri.org/semeval2014/task1/) for the two subtasks of (i) Relatedness (i.e., predicting the de-gree of semantic similarity between two sentences), and (ii) Entailment (i.e., detecting the entailment relation holding between two sentences). It consists of 9,840 English sentence pairs, built starting from two existing sets: the 8K ImageFlickr data
and the  SemEval 2012 STS MSR-Video Description data set. [download](http://hlt-services4.fbk.eu:8080/artifactory/repo/eu/excitementproject/eop-resources/data-sets/SICK.zip)

We also ran some experiments on the **OMQ** dataset, a RTE-style dataset semi-automatically created from manually categorized German customer requests. More details about the dataset and a download link can be found [here](http://www.dfki.de/~neumann/resources/omqdata.html).