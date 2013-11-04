-
## Download grobid from github
Clone source code from github:
> git clone https://github.com/grobid/grobid.git

Or download directly the zip file:
> https://github.com/grobid/grobid/zipball/master

## Build the project
In the main directory:
> mvn clean install

If you get an error (typically: "Caused by: org.apache.maven.plugin.MojoFailureException: There are test failures. Please refer to /path/to/grobid/grobid-core/target/surefire-reports for the individual test results."), try compiling  with:
> mvn -Dmaven.test.skip=true clean install

or:

> mvn -DskipTests=true clean install


## Launch the batch
Go in grobid-core directory:
> cd grobid-core/

Go in the directory where the jar have been compiled:
> cd target/

Launch the batch. The following command display the help:
> java -jar grobid-core-`<current version>`.one-jar.jar -h

The available batch commands are listed bellow. For all the commands, -Xmx1024m is used to set the JVM memory to avoid OutOfMemoryException given into the current size of the Grobid models.


### processHeader
Will extract and normalize the header of pdf files. The needed parameters for that command are:
* -gH: path to grobid-home directory
* -dIn: path to the directory of input pdf files
* -dOut: path to the output directory

Exemple:
> java -Xmx1024m -jar grobid-core-0.2.10.one-jar.jar -gH /path/to/Grobid/grobid/grobid-home -gP /path/to/Grobid/grobid-home/config/grobid.properties -dIn /path/to/input/directory -dOut /path/to/output/directory -exe processHeader 

WARNING: the expected extension of the PDF files to be processed is .pdf

### processFullText
Will extract and normalize the full text of pdf files. The needed parameters for that command are:
* -gH: path to grobid-home directory
* -dIn: path to the directory of input pdf files
* -dOut: path to the output directory

Exemple:
> java -Xmx1024m -jar grobid-core-0.2.10.one-jar.jar -gH /path/to/Grobid/grobid/grobid-home -gP /path/to/Grobid/grobid-home/config/grobid.properties -dIn /path/to/input/directory -dOut /path/to/output/directory -exe processFullText 

WARNING: the expected extension of the PDF files to be processed is .pdf

### processDate
Will process, extract and format the date given in input. The needed parameters for that command are:
* -gH: path to grobid-home directory
* -s: the input date to format

Exemple:
> java -Xmx1024m -jar grobid-core-0.2.10.one-jar.jar -gH /path/to/Grobid/grobid/grobid-home -gP /path/to/Grobid/grobid-home/config/grobid.properties -exe processDate -s "some date to extract and format"


### processAuthorsHeader
Will process, extract and format the authors given in input. The needed parameters for that command are:
* -gH: path to grobid-home directory
* -s: the input

Exemple:
> java -Xmx1024m -jar grobid-core-0.2.10.one-jar.jar -gH /path/to/Grobid/grobid/grobid-home -gP /path/to/Grobid/grobid-home/config/grobid.properties -exe processAuthorsHeader -s "some authors"


### processAuthorsCitation
Will process, extract and format the authors given in input. The needed parameters for that command are:
* -gH: path to grobid-home directory
* -s: the input

Exemple:
> java -Xmx1024m -jar grobid-core-0.2.10.one-jar.jar -gH /path/to/Grobid/grobid/grobid-home -gP /path/to/Grobid/grobid-home/config/grobid.properties -exe processAuthorsCitation -s "some authors"


### processAffiliation
Will process, extract and format the affiliation given in input. The needed parameters for that command are:
* -gH: path to grobid-home directory
* -s: the input

Exemple:
> java -Xmx1024m -jar grobid-core-0.2.10.one-jar.jar -gH /path/to/Grobid/grobid/grobid-home -gP /path/to/Grobid/grobid-home/config/grobid.properties -exe processAffiliation -s "some affiliation"


### processRawReference
Will process, extract and format the raw reference given in input. The needed parameters for that command are:
* -gH: path to grobid-home directory
* -s: the input

Exemple:
> java -Xmx1024m -jar grobid-core-0.2.10.one-jar.jar -gH /path/to/Grobid/grobid/grobid-home -gP /path/to/Grobid/grobid-home/config/grobid.properties -exe processRawReference -s "a reference string"


### createTrainingHeader
Will generate some training for header data from PDF files. The needed parameters for that command are:
* -gH: path to grobid-home directory
* -dIn: path to the directory of input pdf files
* -dOut: path to save the trained data

Exemple:
> java -Xmx1024m -jar grobid-core-0.2.10.one-jar.jar -gH /path/to/Grobid/grobid/grobid-home -gP /path/to/Grobid/grobid-home/config/grobid.properties -dIn /path/to/input/directory -dOut /path/to/output/directory -exe createTrainingHeader

WARNING: the expected extension of the PDF files to be processed is .pdf


### createTrainingFulltext
Will generate some training for full text data from PDF files. The needed parameters for that command are:
* -gH: path to grobid-home directory
* -dIn: path to the directory of input pdf files
* -dOut: path to save the trained data

Exemple:
> java -Xmx1024m -jar grobid-core-0.2.10.one-jar.jar -gH /path/to/Grobid/grobid/grobid-home -gP /path/to/Grobid/grobid-home/config/grobid.properties -dIn /path/to/input/directory -dOut /path/to/output/directory -exe createTrainingFulltext

WARNING: the expected extension of the PDF files to be processed is .pdf


### processCitationPatentTEI
Will process, extract and format the citations in the patents encoded in TEI given in input. The needed parameters for that command are:
* -gH: path to grobid-home directory
* -dIn: path to the directory of input tei files
* -dOut: path to save the tei annotated data

Exemple:
> java -Xmx1024m -jar grobid-core-0.2.10.one-jar.jar -gH /path/to/Grobid/grobid/grobid-home -gP /path/to/Grobid/grobid-home/config/grobid.properties -dIn /path/to/input/directory -dOut /path/to/output/directory -exe processCitationPatentTEI

WARNING: extension of the TEI files to be processed must be .tei or .tei.xml

### processCitationPatentST36
Will process, extract and format the citations in the patents encoded in ST.36 given in input. The needed parameters for that command are:
* -gH: path to grobid-home directory
* -dIn: path to the directory of input xml files
* -dOut: path to save the tei results

Exemple:
> java -Xmx1024m -jar grobid-core-0.2.10.one-jar.jar -gH /path/to/Grobid/grobid/grobid-home -gP /path/to/Grobid/grobid-home/config/grobid.properties -dIn /path/to/input/directory -dOut /path/to/output/directory -exe processCitationPatentST36

WARNING: extension of the ST.36 files to be processed must be .xml

### processCitationPatentTXT
Will process, extract and format the citations in the patents encoded in UTF-8 text given in input. The needed parameters for that command are:
* -gH: path to grobid-home directory
* -dIn: path to the directory of input text files
* -dOut: path to save the tei results

Exemple:
> java -Xmx1024m -jar grobid-core-0.2.10.one-jar.jar -gH /path/to/Grobid/grobid/grobid-home -gP /path/to/Grobid/grobid-home/config/grobid.properties -dIn /path/to/input/directory -dOut /path/to/output/directory -exe processCitationPatentTXT

WARNING: extension of the text files to be processed must be .txt, and expected encoding is UTF-8

### processCitationPatentPDF
Will process, extract and format the citations in the patents available in pdf given in input. The needed parameters for that command are:
* -gH: path to grobid-home directory
* -dIn: path to the directory of input pdf files
* -dOut: path to save the tei results

Exemple:
> java -Xmx1024m -jar grobid-core-0.2.10.one-jar.jar -gH /path/to/Grobid/grobid/grobid-home -gP /path/to/Grobid/grobid-home/config/grobid.properties -dIn /path/to/input/directory -dOut /path/to/output/directory -exe processCitationPatentPDF

WARNING: extension of the text files to be processed must be .pdf 

### createTrainingCitationPatent
Will generate some training for patent citation data, taking as input ST.36 files. The needed parameters for that command are:
* -gH: path to grobid-home directory
* -dIn: path to the directory of input pdf files
* -dOut: path to save the trained data

Exemple:
> java -Xmx1024m -jar grobid-core-0.2.10.one-jar.jar -gH /path/to/Grobid/grobid/grobid-home -gP /path/to/Grobid/grobid-home/config/grobid.properties -dIn /path/to/input/directory -dOut /path/to/output/directory -exe createTrainingCitationPatent

WARNING: extension of the ST.36 files to be processed must be .xml
