Make a new 3_salmon directory.

`mkdir 3_salmon`

Load .fastq files again.

`ln -s /lustre/isaac/proj/UTK0208/test4/raw_data/*fastq .`

Create another analysis script.

`nano salmon.qsh`

      #!/bin/bash
      #SBATCH -J salmon
      #SBATCH --nodes=1
      #SBATCH --ntasks=4
      #SBATCH -A ISAAC-UTK0208
      #SBATCH -p condo-epp622
      #SBATCH -q condo
      #SBATCH -t 00:20:00
      #SBATCH --mem-per-cpu=4G
      #SBATCH --array=1-12
      #SBATCH --mail-type=BEGIN,END,FAIL
      #SBATCH --mail-user=pli27@vols.utk.edu

      readonefile=$(sed -n -e "${SLURM_ARRAY_TASK_ID} p" filenames.txt)
      echo "readonefile is $readonefile"

      quantdir=$(echo $readonefile | sed 's/.fastq/_quant/')
      echo "quantdir is $quantdir"

      time \
      /lustre/isaac/proj/UTK0208/rnaseq/software/salmon-1.9.0_linux_x86_64/bin/salmon \
      quant \
      -i ../../../raw_data/salmon_transcripts_index \
      -l IU \
      -r $readonefile \
      --validateMappings \
      -o $quantdir \
      --threads 4

We use one nodes and 4 cores and each task's estimated time is 20 min. 

Index file is from ../../../raw_data/salmon_transcripts_index \

Lib is IU

Single pair so use -r

Output name is names without .fastq and add _quant
