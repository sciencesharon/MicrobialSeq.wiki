# How to use my add_genomes_kraken.sh to create custom kraken2 bacterial databases

This script utilizes kraken2 and enables the automated addition of custom genomes (at the strain level only) to the kraken2db for bacteria. It takes the input of .fna genome files and automatically formats and updates the appropriate files within the kraken2db with your genomes. 

## Files needed to run this script

First, you will need the helper python script [updatefna.py](https://github.com/sciencesharon/MicrobialSeq/blob/main/updatefna.py) which can be found within the Microbial Seq repository. 

Second, you will need to download your .fna files from [NCBI Genome](https://www.ncbi.nlm.nih.gov/datasets/genome/). 

Third, you will need to make a tab delimited .txt files with information about your genomes. This file should be called "parent_and_strain_ids.txt" and contain the parent NCBI taxID and the strain taxID. When you are adding strain level genomes, the parent NCBI taxID is that of the species. 

Example [parent_and_strain_ids.txt](https://github.com/user-attachments/files/18537989/parent_and_strain_ids.txt)

Last, you will need to make another tab delimited .txt file with the genome designation, the name of the strain, and the NCBI taxID. 

Example [straininfo.txt](https://github.com/user-attachments/files/18537991/straininfo.txt)

Important note: if the strain ID and the parent species ID are the SAME in NCBI, create a new strainID number for that organism and input that in both your parent_and_strain_ids.txt and straininfo.txt files!

## How to set up your genome directory

Download your .fna.gz files to a single directory and unzip them. Within that directory (do not nest in any subdirectories), also save your parent_and_strain_ids.txt and straininfo.txt files

Example 

`wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/173/435/GCF_000173435.1_ASM17343v1/GCF_000173435.1_ASM17343v1_genomic.fna.gz`

`wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/041/357/755/GCF_041357755.1_ASM4135775v1/GCF_041357755.1_ASM4135775v1_genomic.fna.gz`

`gunzip *.fna`

## How to utilize the script

### Help screen

`./add_genomes_kraken.sh --help` will bring up the help screen and all available options for the script: 

`--builddb               Build a Kraken2 database with bacteria`

`--db-dir <path>         Specify an existing or new directory for the Kraken2 database (default: ./kraken2db)`

`--db-threads <num>      Specify the number of threads to use for building the database (default: 1)`

`--fna-dir <path>        Directory containing .fna files and strain info .txt file (required for --update-fna, --append-library, --append-prelim, --append-names, and --append-nodes)`

`--update-fna            Run the Python script to update .fna headers`

`--append-library        Append cleaned .fna files to the Kraken2 library`

`--append-prelim         Append cleaned .fna files to prelim_map.txt`

`--append-names          Append cleaned .fna files to names.dmp`

`--append-nodes          Append entries to nodes.dmp using parent and strain taxids`

`--cleanup               Remove .k2d, .map, and .txt files from the top-level Kraken2 database directory`

`--rebuild-db            Rebuild the Kraken2 database after cleanup`

`--build-bracken         Build Bracken files after rebuilding the Kraken2 database`

`--read-length <num>     Specify the read length for Bracken build (required for --build-bracken)`

`--kmer-length <num>     Specify the k-mer length for Bracken build (required for --build-bracken)`

`--strain-nodes-file <path>  Specify the path to the parent_and_strain_ids.txt file (optional if --fna-dir is provided)`

`--help                  Display this help message`


### Building the Kraken2db

You must use either of these options:

If you need to build the kraken2db, use --builddb and --db-dir to designate a path to write the kraken2db. If you do not designate a path for --db-dir, it will be built in the current directory.

If you have already built the kraken2db, designate the path to your kraken2db with --db-dir /path/to/kraken2db

### Genome directory

You must point to your genome directory with --fna-dir

`--fna-dir /path/to/genome-directory` 

### Python Script

You also must point to the helper python script with --python-script

`--python-script /path/to/updatefna.py`

### Export Kraken & Bracken to your path

If you have not already added the programs to the path before running the script, you can optionally add the path for kraken2 & bracken programs when you run it using --kraken-path and --bracken-path

`--kraken-path /path/to/kraken2.1.3`

`--bracken-path /path/to/Bracken-2.9`

### If you want to use the script step by step, you can use these options separately in this order 

`--update-fna            Run the Python script to update .fna headers`

`--append-library        Append cleaned .fna files to the Kraken2 library`

`--append-prelim         Append cleaned .fna files to prelim_map.txt`

`--append-names          Append cleaned .fna files to names.dmp`

`--append-nodes          Append entries to nodes.dmp using parent and strain taxids`

`--cleanup               Remove .k2d, .map, and .txt files from the top-level Kraken2 database directory`

`--rebuild-db            Rebuild the Kraken2 database after cleanup`

If you don't want to do it step by step, don't designate these options & the script will automatically continue through to rebuilding the kraken2db. 

### Build Bracken

You can also optionally build Bracken files with your new custom kraken2db with the --build-bracken option. 

If you specify --build-bracken, you must also designate your desired k-mer length and read-length of your .fastq files using --kmer-length and --read-length, respectively.

`--kmer-length 35`

`--read-length 75` 

### Example full command

To build custom kraken database only:

./add_genomes_kraken.sh \
--builddb \
--db-dir /path/to/build/kraken2db_custom \
--fna-dir /path/to/genome-directory \
--python-script /path/to/updatefna.py \
--kraken-path /programs/kraken2.1.3 


To build both custom kraken2db and bracken:

./add_genomes_kraken.sh \
--builddb \
--db-dir /path/to/build/kraken2db_custom \
--fna-dir /path/to/genome-directory \
--python-script /path/to/updatefna.py \
--kraken-path /programs/kraken2.1.3 \
--bracken-path /programs/Bracken-2.9 \
--build-bracken \
--read-length 75 \
--kmer-length 35






 