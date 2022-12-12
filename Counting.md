We use grep to find each countings from Star and Salmon.

`grep 'Uniquely mapped reads %' ../2_star/*Log.final.out`

`grep '% of reads mapped to multiple loci' ../2_star/*Log.final.out`

`grep '% of reads mapped to too many loci' ../2_star/*Log.final.out`

`grep '% of reads unmapped: too many mismatches' ../2_star/*Log.final.out`

`grep '% of reads unmapped: too short' ../2_star/*Log.final.out`

`grep '% of reads unmapped: other' ../2_star/*Log.final.out`

`grep '% of chimeric reads' ../2_star/*Log.final.out`



`grep 'Number of mappings discarded because of alignment score' *.out`

`grep 'Number of fragments entirely discarded because of alignment score' *.out`

`grep 'Number of fragments discarded because they are best-mapped to decoys' *.out`

`grep 'Number of fragments discarded because they have only dovetail (discordant) mappings to valid targets' *.out`

`grep 'Mapping rate' *.out`



`grep 'Prupe.6G364900' *Gene.out.tab`

`grep 'Prupe.1G531100' *Gene.out.tab`

`grep 'Prupe.1G531400' *Gene.out.tab`

`grep 'Prupe.1G549600' *Gene.out.tab`

Go to 3_salmon directory

`cd ../3_salmon`

`grep 'Prupe.6G364900.1' *_quant/quant.sf`

`grep 'Prupe.1G531100.1' *_quant/quant.sf`

`grep 'Prupe.1G531100.2' *_quant/quant.sf`

`grep 'Prupe.1G531400.1' *_quant/quant.sf`

`grep 'Prupe.1G549600.1' *_quant/quant.sf`

`grep 'Prupe.1G549600.2' *_quant/quant.sf`

`grep 'Prupe.1G549600.3' *_quant/quant.sf`

