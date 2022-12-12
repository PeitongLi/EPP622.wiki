Make a new directory to run Star

`ln -s /lustre/isaac/proj/UTK0208/test4/raw_data/*fastq .`

Create a text file of all the .fastq files

`ls *.fastq > filenames.txt`

Create an analysis script and email me if the work begins, ends, or fails.

Use 1 nodes, 8 cores estimated time is 2 hours. Input file is from filename.txt, output name is names without .fastq

Genome directory is /lustre/isaac/proj/UTK0208/rnaseq/raw_data/STAR_gtf_idx \, and count the analysis by star by GeneCounts.

`nano starCount.qsh`

     `#!/bin/bash
      #SBATCH -J star-mapTA
      #SBATCH --nodes=1
      #SBATCH --ntasks=8
      #SBATCH -A ISAAC-UTK0208
      #SBATCH -p condo-epp622
      #SBATCH -q condo
      #SBATCH -t 02:00:00
      #SBATCH --mem-per-cpu=8G
      #SBATCH --array=1-12
      #SBATCH --mail-type=BEGIN,END,FAIL
      #SBATCH --mail-user=pli27@vols.utk.edu

      module load star

      readonefile=$(sed -n -e "${SLURM_ARRAY_TASK_ID} p" filenames.txt)
      echo "readonefile is $readonefile"

      outprefix=$(echo $readonefile | sed 's/.fastq//')
      echo "outprefix is $outprefix"

      time \
      STAR \
      --genomeDir /lustre/isaac/proj/UTK0208/rnaseq/raw_data/STAR_gtf_idx \
      --runThreadN 8 \
      --readFilesIn $readonefile \
      --outFileNamePrefix $outprefix \
      --outSAMtype BAM SortedByCoordinate \
      --quantMode TranscriptomeSAM GeneCounts`


 