h1. Documentation of Scripts in the MakeSpace Repository

h2. compressFastq.sh

h3. Purpose

p. The purpose of this script is to compress all the fastq files beneath a specific directory. The script recursively visits each subdirectory and submits a job to a compute cluster using the "openlava":https://github.com/openlava bsub command.

h3. Usage

1. cd to the directory of interest. Below this directory should reside a set of subdirectories containing the fastq files. These directories can contain more subdirectories that contain additional fastq files.
2. ./compressFastq.sh

