Make a new fastqc directory and load samples.


`mkdir 1_fastqc`


`ln -s /lustre/isaac/proj/UTK0208/test4/raw_data/*fastq .`


Create an analysis script. Open fastqc.qsh


`nano fastqc.qsh`

    `#!/bin/bash
     #SBATCH -J fastqc
     #SBATCH --nodes=1
     #SBATCH --ntasks=1
     #SBATCH -A ISAAC-UTK0208
     #SBATCH -p condo-epp622
     #SBATCH -q condo
     #SBATCH -t 00:30:00

     module load fastqc

     fastqc *fastq`


Run fastqc to check quality of RNAseq.


`sbatch fastqc.qsh`


security copy to our own laptop and check them


`scp pli27@login.isaac.utk.edu:/lustre/isaac/proj/UTK0208/rnaseq/analysis/pli27_4/1_fastqc/*.html`


