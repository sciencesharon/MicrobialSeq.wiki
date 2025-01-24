# How to use kraken_bracken.sh

The script kraken_bracken.sh is a shell script intended to streamline analysis with [kraken2](https://github.com/DerrickWood/kraken2) and [bracken](https://github.com/jenniferlu717/Bracken) and output formatted files easily input to R for downstream analysis.

##  Script argument usage

`--fastq-dir  Directory containing .fastq files`

`--kraken-db  Directory containing kraken2 database`

`--kraken-confidence  Confidence value for kraken2 (Default 0.1)`

`--kraken-min-hit-groups  Minimum hit group value for kraken2 (Default 2)`

`--threads  Number of threads for process`

`--bracken  Optional argument to run bracken after kraken2`

`--bracken-read-length  Numerical value for .fastq file read length (Required if using --bracken)`

`--kraken-path Path to kraken program`

`--bracken-path Path to bracken program`

## Prior to using kraken_bracken.sh 

You must build both the kraken2db if using for kraken2. If using bracken option, you must also build the bracken database files prior to running. 

Example for building kraken2db:

`kraken2-build --build --db /path/to/kraken2db`

Example for building bracken database files:

`bracken-build -d /path/to/kraken2db -l 75 -k 25`

More information for building these databases can be found on the respective github pages for these tools :) 

## Example full command

If running only kraken:

./kraken_bracken.sh \
--kraken-path /path/to/kraken2 \
--fastq-dir /path/to/fastq-files \
--kraken-db /path/to/kraken2db 


If running both kraken and bracken:

./kraken_bracken.sh \
--kraken-path /path/to/kraken2 \
--bracken-path /path/to/bracken \
--fastq-dir /path/to/fastq-files \
--kraken-db /path/to/kraken2db \
--bracken \
--bracken-read-length 75
