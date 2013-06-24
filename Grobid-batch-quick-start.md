-
## Download grobid from github
Clone source code from github:
> git clone https://github.com/grobid/grobid.git

Or download directly the zip file:
> https://github.com/grobid/grobid/zipball/master

## Set the training dataset for grobid-home
Create a link to the provided dataset:
> cd grobid-home/ ; ln -s ../grobid-trainer/resources/dataset/ ; cd ..

Or copy the dataset sub-directory:
> cd grobid-home/ ; cp -r ../grobid-trainer/resources/dataset/ . ; cd ..

## Build the project
In the main directory:
> mvn clean install

## Launch the batch
Go in grobid-core directory:
> cd grobid-core/

Go in the directory where the jar have been compiled:
> cd target/

Launch the batch. The following command display the help:
> java -jar grobid-core-`<current version>`.one-jar.jar -h

The available batch commands are listed bellow. For all the commands, -Xmx1024m is used to set the JVM memory to avoid OutOfMemoryException given into the current size of the Grobid models.


### processHeader
Will process the header of pdf files. The needed parameters for that command are:
* -gH: path to grobid-home directory
* -dIn: path to the directory of input pdf files
* -dOut: path to the output directory

Exemple:
> java -Xmx1024m -jar grobid-core-0.2.6.one-jar.jar -gH /path/to/Grobid/grobid/grobid-home -gP /path/to/Grobid/grobid-home/config/grobid.properties -dIn /path/to/input/directory -dOut /path/to/output/directory -exe createTrainingHeader 


### processFullText
Will process the full text of pdf files. The needed parameters for that command are:
* -gH: path to grobid-home directory
* -dIn: path to the directory of input pdf files
* -dOut: path to the output directory

Exemple:
> java -Xmx1024m -jar grobid-core-0.2.6.one-jar.jar -gH /path/to/Grobid/grobid/grobid-home -gP /path/to/Grobid/grobid-home/config/grobid.properties -dIn /path/to/input/directory -dOut /path/to/output/directory -exe processFullText 


### processDate
Will process extract and format the date given in input. The needed parameters for that command are:
* -gH: path to grobid-home directory
* -s: the input date to format

Exemple:
> java -Xmx1024m -jar grobid-core-0.2.6.one-jar.jar -gH /path/to/Grobid/grobid/grobid-home -gP /path/to/Grobid/grobid-home/config/grobid.properties -exe processDate -s "some date to extract and format"


### processAuthorsHeader
Will process extract and format the authors given in input. The needed parameters for that command are:
* -gH: path to grobid-home directory
* -s: the input

Exemple:
> java -Xmx1024m -jar grobid-core-0.2.6.one-jar.jar -gH /path/to/Grobid/grobid/grobid-home -gP /path/to/Grobid/grobid-home/config/grobid.properties -exe processAuthorsHeader -s "some authors"


### processAuthorsCitation
Will process extract and format the authors given in input. The needed parameters for that command are:
* -gH: path to grobid-home directory
* -s: the input

Exemple:
> java -Xmx1024m -jar grobid-core-0.2.6.one-jar.jar -gH /path/to/Grobid/grobid/grobid-home -gP /path/to/Grobid/grobid-home/config/grobid.properties -exe processAuthorsCitation -s "some authors"


### processAffiliation
Will process extract and format the affiliation given in input. The needed parameters for that command are:
* -gH: path to grobid-home directory
* -s: the input

Exemple:
> java -Xmx1024m -jar grobid-core-0.2.6.one-jar.jar -gH /path/to/Grobid/grobid/grobid-home -gP /path/to/Grobid/grobid-home/config/grobid.properties -exe processAffiliation -s "some affiliation"


### processRawReference
Will process extract and format the raw reference given in input. The needed parameters for that command are:
* -gH: path to grobid-home directory
* -s: the input

Exemple:
> java -Xmx1024m -jar grobid-core-0.2.6.one-jar.jar -gH /path/to/Grobid/grobid/grobid-home -gP /path/to/Grobid/grobid-home/config/grobid.properties -exe processRawReference -s "some affiliation"


### createTrainingHeader
Will generate some training for header data. The needed parameters for that command are:
* -gH: path to grobid-home directory
* -dIn: path to the directory of input pdf files
* -dOut: path to save the trained data

Exemple:
> java -Xmx1024m -jar grobid-core-0.2.6.one-jar.jar -gH /path/to/Grobid/grobid/grobid-home -gP /path/to/Grobid/grobid-home/config/grobid.properties -dIn /path/to/input/directory -dOut /path/to/output/directory -exe createTrainingHeader


### createTrainingFulltext
Will generate some training for full text data. The needed parameters for that command are:
* -gH: path to grobid-home directory
* -dIn: path to the directory of input pdf files
* -dOut: path to save the trained data

Exemple:
> java -Xmx1024m -jar grobid-core-0.2.6.one-jar.jar -gH /path/to/Grobid/grobid/grobid-home -gP /path/to/Grobid/grobid-home/config/grobid.properties -dIn /path/to/input/directory -dOut /path/to/output/directory -exe createTrainingFulltext


### createTrainingPatentcitations
Will generate some training for patent citation data. The needed parameters for that command are:
* -gH: path to grobid-home directory
* -dIn: path to the directory of input pdf files
* -dOut: path to save the trained data

Exemple:
> java -Xmx1024m -jar grobid-core-0.2.6.one-jar.jar -gH /path/to/Grobid/grobid/grobid-home -gP /path/to/Grobid/grobid-home/config/grobid.properties -dIn /path/to/input/directory -dOut /path/to/output/directory -exe createTrainingPatentcitations


