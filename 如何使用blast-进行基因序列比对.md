 makeblastdb -in data/database.fasta -dbtype nucl -parse_seqids
-in为输入


blastn -db database.fasta -query Trinity.fasta -outfmt 6 >> result
-db指定数据库
-query 指定查询的fasta文件
-outfmt 指定输出的格式
>>指定输出的文件