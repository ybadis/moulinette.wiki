# Welcome to the Moulinette wiki!

## Requirements
1. [sra-tools](https://ncbi.github.io/sra-tools/install_config.html). Tested with version 2.9.6.
1. [edirect](https://dataguide.nlm.nih.gov/edirect/install.html)
1. [usearch](https://www.drive5.com/usearch/download.html). 32-bit version is free.
1. [NCBI Blast](https://blast.ncbi.nlm.nih.gov/Blast.cgi?PAGE_TYPE=BlastDocs&DOC_TYPE=Download) Tested with version 2.9.0.

## How to download the code

`git clone https://github.com/ybadis/moulinette.git`

## How to run the code

The folder data contains some sample files to run Moulinette, you can run it typing:

`cd moulinette`

`./Moulinette.sh -q data/query.fa -l data/runlist.txt -p 0.8 -n 100 -t 98.5 -e 1e-100 -m 16 -o tmp`

You will be asked to check your input and type "y" and Enter to continue.
