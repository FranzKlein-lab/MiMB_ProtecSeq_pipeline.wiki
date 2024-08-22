## Details of Setup B 
Red Hat Enterprise Linux 9.3.0, AWS (Amazon Web Services) instance (Elastic Cloud EC2, Ohio us-east-2a, AMD EPYC 7000 , max 2.5GHz), x86 (64bit), 8 virtual CPUs (threads), 32GB RAM

Software versions diverging from setup A:  
* cutadapt, v.4.6
* Java, openjdk 20.0.2
* samtools, v.1.19  
* seqtk, v.1.4
* R, v.4.3.1

Runtime of cutadapt adapter clipping:  
10 - 12.5 microsec per read

Runtime of species-specific alignments:  
~ 3:50 hrs for all three example samples

