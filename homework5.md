> _（1）我们提供的bam文件COAD.ACTB.bam是单端测序分析的结果还是双端测序分析的结果？为什么？(提示：可以使用samtools flagstat）_
```
samtools flagstat COAD.ACTB.bam

# 输出结果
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

"Secondary alignment" 是指在比对结果中的次要比对记录。在某些情况下，一条测序读取可能比对到多个位置，而主要比对通常是选择的最佳比对位置。次要比对则是指次优的比对位置，通常是与主要比对位置相似度较低的位置。通常，次要比对记录会在BAM文件中使用特定的flag值标识，flag值为256。次要比对记录对于一些应用很重要，例如分析重复序列或具有多个拷贝的基因。通过查看次要比对记录，研究人员可以更全面地理解测序数据，包括那些比对到多个位置的读取。次要比对记录通常保留在BAM文件中，以便进行后续的分析和研究，但也可以根据具体需求进行过滤或筛选。

```
# "256" 是SAM/BAM格式中用于表示secondary alignment的flag值，并使用wc -l命令来计算它们的数量。
samtools view -f 256 COAD.ACTB.bam | wc -l

# 输出结果
4923
```

***

> _（3）请根据hg38.ACTB.gff计算出在ACTB基因的每一条转录本中都被注释成intron的区域，以bed格式输出。并提取COAD.ACTB.bam中比对到ACTB基因intron区域的bam信息，后将bam转换为fastq文件。_
