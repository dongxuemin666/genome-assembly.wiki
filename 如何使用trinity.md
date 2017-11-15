 fastq-dump --defline-seq '@$sn[_$rn]/$ri' --split-files SRR900846



nohup  Trinity --seqType fq --max_memory 50G --single SRR900846_1.fastq --output /data01/dongxuemin/nature/result_trinity  --CPU 6 &

