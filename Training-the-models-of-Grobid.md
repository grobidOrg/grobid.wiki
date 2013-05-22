
## Models

Grobid uses different CRF models depending on the labeling task to be realized. For a complex extraction and parsing tasks (for instance header extraction and parsing), several models are used in cascade. The current models are the following:

* affiliation
* date
* citation
* header
* name-citation
* name-header
* patent

The following models are experimental:

* chemical entities
* fulltext
* ebook

The models are located under grobid-home/models. Each of these models can be retrained using amended or additional training data. 

## Train and evaluate

The sub-project grobid-trainer is be used for training. The training data is located under the grobid-trainer/resources folder, more precisely under grobid-trainer/resources/dataset/*MODEL*/corpus/ 
where *MODEL* is the name of the model (so for instance, grobid-trainer/resources/dataset/date/corpus/). 

When generating a new model, a segmentation of data can be done (e.g. 80%-20%) between TEI files for training and for evaluating. Data for training have to be present under `grobid-trainer/resources/dataset/header/corpus/<tei or headers given extension>`, and data for evaluation under `grobid-trainer/resources/dataset/header/evaluation/<tei or headers given extension>`. The evaluation set can be empty. 
	
Given the possible need to run the training and the evaluation of the new model separately or not, there are two ways to generate the new model and run the evaluation. For both methods, the new generated model is saved directly under grobid-home and replace the previous one. A rollback can be made by replacing the newly generated model by the backup record (`<model name>.crf.old`).

### Train and evaluation in one command
Run the following maven command to execute both training and evaluation: 
> mvn generate-resources -P`<maven goal. I.E: train_name_header>` -e.

The goal names, are set in the file grobid-trainer/pom.xml

### Train and evaluation separately
Go in grobid-trainer/target and run the class TrainerRunner:

Train (genarate the new model):
> java -Xmx1024m -jar grobid-trainer-`<current version>`.one-jar.jar 0 `<name of the model>` -gH /path/to/grobid-home

Evaluate:
> java -Xmx1024m -jar grobid-trainer-`<current version>`.one-jar.jar 1 `<name of the model>` -gH /path/to/grobid-home

Several runs with different files to evaluate can be made to have a more reliable evaluation (e.g. 10 fold cross-validation). For the time being, such segmentation and iterative evaluation is not implemented. 

***


## Generation of training data
	
To generate some training datas from some input pdf, the batch grobid-core-`<current version>`.one-jar.jar can be used: [Grobid batch](https://github.com/grobid/grobid/wiki/Grobid-batch-quick-start) (createTrainingHeader, createTrainingFulltext, createTrainingPatentcitations).

For each pdf in input directory GROBID generates 1 header file (`*.header`)  and a collection (one per model used) of TEI files (`*.tei.xml`). Each model has separate training data, and thus uses separate files. So we have one file for header (`*.header.tei.xml`), one for names, one for dates, etc...

If you wish to maintain the training corpus as gold standard, these automatically generated data have to be checked and corrected manually before being moved to the training/evaluation folder of the corresponding model. 


	
