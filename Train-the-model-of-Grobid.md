To generate some training datas from some input pdf, the batch grobid-core-`<current version>`.one-jar.jar can be used: [Grobid batch](https://github.com/grobid/grobid/wiki/Grobid-batch-quick-start) (createTrainingHeader, createTrainingFulltext, createTrainingPatentcitations).

For each pdf in input directory GROBID generates 1 header file (`*.header`)  and a collection (one per model used) of TEI files (`*.tei.xml`). Each model has separate training data, and thus uses separate files. So we have one file for header (`*.header.tei.xml`), one for names, one for dates, etc...

These data have to be checked and corrected if needed before going further.

When generating the new model, some segmentation of data has to be done (i.e: 80%-20%) between input file to train or evaluate. Data for training have to be copied under `grobid-trainer/resources/dataset/header/corpus/<tei or headers given extension>`, and data for evaluation under `grobid-trainer/resources/dataset/header/evaluation/<tei or headers given extension>`.

2 different ways are possible to generate the new model and run the evaluation:
### First one
Run the following maven command to execute both training and evaluation: 
> mvn generate-resources -P`<maven goal. I.E: train_name_header>` -e.

The goal names, are set in the file grobid-trainer/pom.xml

### Second one
Go in grobid-trainer/target and run the class TrainerRunner:

Train (genarate the new model):
> java -Xmx1024m -jar grobid-trainer-`<current version>`.one-jar.jar 0 `<name of the model>` -gH /path/to/grobid-home

Evaluate:
> java -Xmx1024m -jar grobid-trainer-`<current version>`.one-jar.jar 1 `<name of the model>` -gH /path/to/grobid-home

***

The models are the following:
* affiliation
* chemical
* date
* citation
* ebook
* fulltext
* header
* name-citation
* name-header
* patent

Several runs with different files to evaluate can be made to have a better evaluation.
The new generated model is saved directly under grobid-home and replace the previous one.
A rollback can be made by replacing the newly generated model by the backup record (`<model name>.crf.old`).