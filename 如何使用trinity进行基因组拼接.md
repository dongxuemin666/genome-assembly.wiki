 fastq-dump --defline-seq '@$sn[_$rn]/$ri' --split-files SRR900846
铭记下载要用这个方式，trinity对文件的格式要求很严格，具体可见trinity的github。



nohup  Trinity --seqType fq --max_memory 50G --single SRR900846_1.fastq --output /data01/dongxuemin/nature/result_trinity  --CPU 6 &

