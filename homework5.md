> _（1）我们提供的bam文件COAD.ACTB.bam是单端测序分析的结果还是双端测序分析的结果？为什么？(提示：可以使用samtools flagstat）_
```
# samtools flagstat COAD.ACTB.bam的结果
185650 + 0 in total (QC-passed reads + QC-failed reads)
4923 + 0 secondary
0 + 0 supplementary
0 + 0 duplicates
185650 + 0 mapped (100.00% : N/A)
0 + 0 paired in sequencing
0 + 0 read1
0 + 0 read2
0 + 0 properly paired (N/A : N/A)
0 + 0 with itself and mate mapped
0 + 0 singletons (N/A : N/A)
0 + 0 with mate mapped to a different chr
0 + 0 with mate mapped to a different chr (mapQ>=5)0
```

COAD.ACTB.bam是单端测序分析的结果，因为：

1. "185650 + 0 in total (QC-passed reads + QC-failed reads)" 表示总的比对数量，这里只提到了单个序列（单端测序）的数量。

2. "0 + 0 paired in sequencing" 表示没有成对测序（双端测序）。

3. "0 + 0 read1" 和 "0 + 0 read2" 表示没有成对的读取，而是单一的读取（read1和read2通常是双端测序中的一对）。

***

> _（2）查阅资料回答什么叫做"secondary alignment"？并统计提供的bam文件中，有多少条记录属于"secondary alignment?" （提示：可以使用samtools view -f 获得对应secondary alignment的records进行统计）_

```
# "256" 是SAM/BAM格式中用于表示secondary alignment的flag值，并使用wc -l命令来计算它们的数量。
samtools view -f 256 COAD.ACTB.bam | wc -l
# 输出结果
4923
```
