******1. ******Welcome to the TSS wiki

The website for the project is [here](http://ettwiller.github.io/TSS/). 
  
The pipeline to call TSS at one base resolution is the following : 
1. *[1] Quality and adaptor trimming of the reads
1. *[2] Mapping the reads to the reference genome : RECOMMENDED FOR 1 BASE RESOLUTION : Bowtie2 --local 
1. *[3] bam2firstbasegtf.pl --bam control.bam --cutoff 0 > control.gtf 
1. *[4] bam2firstbasegtf.pl --bam cappable.bam --cutoff 1.5 > enriched.gtf 
1. *[5] filter_tss.pl --tss enriched.gtf --control control.gtf --cutoff 0 > TSS_enriched.gtf 
1. *[6] cluster_tss.pl --tss TSS_enriched.gtf --cutoff 5 > TSS_enriched_cluster_5.gtf
  
If you do not have a control, you can skip the filtering step :
*[1] Quality and adaptor trimming of the reads
*[2] Mapping the reads to the reference genome : RECOMMENDED FOR 1 BASE RESOLUTION : Bowtie2 --local 
*[3] bam2firstbasegtf.pl --bam cappable.bam --cutoff 1.5 > enriched.gtf 
*[4] cluster_tss.pl --tss TSS_enriched.gtf --cutoff 5 > TSS_enriched_cluster_5.gtf

