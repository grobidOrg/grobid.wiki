# Build the project
In the main directory:
> mvn clean install

# Lauch the batch
Go in grobid-core directory:
> cd grobid-core

Launch the batch. The following command display the help:
> java -jar grobid-core-`<current version>`.one-jar.jar -h


The available commands to execute are the following ones:
## processHeader
Will process the header of pdf files. The needed parameters for that command are:
* -gH: path to grobid-home directory
* -gP: path to grobid.properties
* -dIn: path to the directory of input pdf files
* -dOut: path to the output directory

Exemple:
> java -Xmx1024m -jar grobid-core-0.2.6.one-jar.jar -gH /path/to/Grobid/grobid/grobid-home -gP /path/to/Grobid/grobid-home/config/grobid.properties -dIn /path/to/input/directory -dOut /path/to/output/directory -exe createTrainingHeader 

The -Xmx1024m is used to set the JVM memory and avoid OutOfMemoryException.


## processFullText
Will process the full text of pdf files. The needed parameters for that command are:
* -gH: path to grobid-home directory
* -gP: path to grobid.properties
* -dIn: path to the directory of input pdf files
* -dOut: path to the output directory

Exemple:
> java -Xmx1024m -jar grobid-core-0.2.6.one-jar.jar -gH /path/to/Grobid/grobid/grobid-home -gP /path/to/Grobid/grobid-home/config/grobid.properties -dIn /path/to/input/directory -dOut /path/to/output/directory -exe processFullText 

The -Xmx1024m is used to set the JVM memory and avoid OutOfMemoryException.


## processDate
Will process extract and format the date given in input. The needed parameters for that command are:
* -gH: path to grobid-home directory
* -gP: path to grobid.properties
* -s: the input date to format

Exemple:
> java -Xmx1024m -jar grobid-core-0.2.6.one-jar.jar -gH /path/to/Grobid/grobid/grobid-home -gP /path/to/Grobid/grobid-home/config/grobid.properties -exe processDate -s "some date to extract and format"

The -Xmx1024m is used to set the JVM memory and avoid OutOfMemoryException.


## processAuthorsHeader
Will process extract and format the authors given in input. The needed parameters for that command are:
* -gH: path to grobid-home directory
* -gP: path to grobid.properties
* -s: the input

Exemple:
> java -Xmx1024m -jar grobid-core-0.2.6.one-jar.jar -gH /path/to/Grobid/grobid/grobid-home -gP /path/to/Grobid/grobid-home/config/grobid.properties -exe processAuthorsHeader -s "some authors"

The -Xmx1024m is used to set the JVM memory and avoid OutOfMemoryException.


## processAuthorsCitation
Will process extract and format the authors given in input. The needed parameters for that command are:
* -gH: path to grobid-home directory
* -gP: path to grobid.properties
* -s: the input

Exemple:
> java -Xmx1024m -jar grobid-core-0.2.6.one-jar.jar -gH /path/to/Grobid/grobid/grobid-home -gP /path/to/Grobid/grobid-home/config/grobid.properties -exe processAuthorsCitation -s "some authors"

The -Xmx1024m is used to set the JVM memory and avoid OutOfMemoryException.


## processAffiliation
Will process extract and format the affiliation given in input. The needed parameters for that command are:
* -gH: path to grobid-home directory
* -gP: path to grobid.properties
* -s: the input

Exemple:
> java -Xmx1024m -jar grobid-core-0.2.6.one-jar.jar -gH /path/to/Grobid/grobid/grobid-home -gP /path/to/Grobid/grobid-home/config/grobid.properties -exe processAffiliation -s "some affiliation"

The -Xmx1024m is used to set the JVM memory and avoid OutOfMemoryException.


## processRawReference
Will process extract and format the raw reference given in input. The needed parameters for that command are:
* -gH: path to grobid-home directory
* -gP: path to grobid.properties
* -s: the input

Exemple:
> java -Xmx1024m -jar grobid-core-0.2.6.one-jar.jar -gH /path/to/Grobid/grobid/grobid-home -gP /path/to/Grobid/grobid-home/config/grobid.properties -exe processRawReference -s "some affiliation"

The -Xmx1024m is used to set the JVM memory and avoid OutOfMemoryException.


## createTrainingHeader
Will generate some training for header data. The needed parameters for that command are:
* -gH: path to grobid-home directory
* -gP: path to grobid.properties
* -dIn: path to the directory of input pdf files
* -dOut: path to save the trained data

Exemple:
> java -Xmx1024m -jar grobid-core-0.2.6.one-jar.jar -gH /path/to/Grobid/grobid/grobid-home -gP /path/to/Grobid/grobid-home/config/grobid.properties -dIn /path/to/input/directory -dOut /path/to/output/directory -exe createTrainingHeader

The -Xmx1024m is used to set the JVM memory and avoid OutOfMemoryException.


## createTrainingFulltext
Will generate some training for full text data. The needed parameters for that command are:
* -gH: path to grobid-home directory
* -gP: path to grobid.properties
* -dIn: path to the directory of input pdf files
* -dOut: path to save the trained data

Exemple:
> java -Xmx1024m -jar grobid-core-0.2.6.one-jar.jar -gH /path/to/Grobid/grobid/grobid-home -gP /path/to/Grobid/grobid-home/config/grobid.properties -dIn /path/to/input/directory -dOut /path/to/output/directory -exe createTrainingFulltext

The -Xmx1024m is used to set the JVM memory and avoid OutOfMemoryException.

## createTrainingPatentcitations
Will generate some training for patent citation data. The needed parameters for that command are:
* -gH: path to grobid-home directory
* -gP: path to grobid.properties
* -dIn: path to the directory of input pdf files
* -dOut: path to save the trained data

Exemple:
> java -Xmx1024m -jar grobid-core-0.2.6.one-jar.jar -gH /path/to/Grobid/grobid/grobid-home -gP /path/to/Grobid/grobid-home/config/grobid.properties -dIn /path/to/input/directory -dOut /path/to/output/directory -exe createTrainingPatentcitations

The -Xmx1024m is used to set the JVM memory and avoid OutOfMemoryException.

