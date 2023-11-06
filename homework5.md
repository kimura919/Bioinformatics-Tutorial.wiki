> _（1）我们提供的bam文件COAD.ACTB.bam是单端测序分析的结果还是双端测序分析的结果？为什么？(提示：可以使用samtools flagstat）_
```
# flagstat对COAD.ACTB.bam中不同flag的reads个数以及所占的比例进行统计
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

由上述结果，我们可以判断COAD.ACTB.bam是单端测序分析的结果，因为：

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

首先写一个脚本把ACTB在gff中第三列为"gene"的interval放在一个bed文件中，第三列为"exon"的intervals放在另外一个bed文件中。
```
#!/bin/bash

gene_bed_file="gene_intervals.bed"
exon_bed_file="exon_intervals.bed"

while IFS=$'\t' read -r -a parts; do
    if [[ ! ${parts[0]} == \#* && ${parts[2]} == "gene" ]]; then
        chrom="${parts[0]}"
        start=$((parts[3] - 1))  # Convert to 0-based coordinates
        end="${parts[4]}"
        echo -e "${chrom}\t${start}\t${end}" >> "${gene_bed_file}"
    elif [[ ! ${parts[0]} == \#* && ${parts[2]} == "exon" ]]; then
        chrom="${parts[0]"
        start=$((parts[3] - 1))  # Convert to 0-based coordinates
        end="${parts[4]}"
        echo -e "${chrom}\t${start}\t${end}" >> "${exon_bed_file}"
    fi
done < "hg38.ACTB.gff"

echo "Gene intervals written to ${gene_bed_file}"
echo "Exon intervals written to ${exon_bed_file}"
```
使用bedtools subtract提取COAD.ACTB.bam中比对到ACTB基因intron区域的bam信息，并将bam转换为fastq文件。
```
# 使用bedtools subtract从gene_intervals中减去exon_intervals
bedtools subtract -a gene_intervals.bed -b exon_intervals.bed > intron_intervals.bed

# 使用bedtools intersect从COAD.ACTB.bam中提取与intron_intervals.bed中的区域匹配的比对信息，并将结果保存为一个新的BAM文件
bedtools intersect -abam COAD.ACTB.bam -b intron_intervals.bed -wa -u > intron_matches.bam

# 使用samtools将intron_matches.bam文件转换为fastq文件
samtools sort -o intron_matches_sorted.bam intron_matches.bam
samtools index intron_matches_sorted.bam
samtools fastq -0 intron_matches.fastq intron_matches_sorted.bam
```
***

> _(4) 利用COAD.ACTB.bam计算出reads在ACTB基因对应的genomic interval上的coverage，以bedgraph格式输出。 （提示：对于真核生物转录组测序向基因组mapping得到的bam文件，bedtools genomecov有必要加-split参数。）_
```
samtools sort COAD.ACTB.bam > COAD.ACTB.sorted.bam
samtools index COAD.ACTB.sorted.bam
bedtools genomecov -ibam COAD.ACTB.sorted.bam -bg -split > COAD.ACTB.coverage.bedgraph
bedtools intersect -a COAD.ACTB.coverage.bedgraph -b gene_intervals.bed -wa > ACTB_coverage.bedgraph
```

***

> _人类基因组的大小是多少?基本组成是怎样的？_

人类基因组的大小约为3.2亿对碱基对,大约2%为编码基因，其余的大部分是非编码区域，包括非编码RNA、调控元件、间隔区域等。

> _人类基因组中有多大的比例可以被转录成非编码RNA？请列举出主要非编码RNA的类型，并用1-2句话对它们的功能进行解释。 注：请说明数字的来源_

人类基因组中大约78%的比例被转录成非编码RNA。

It is estimated that up to 80% of the human genome is transcribed into RNA molecules but less than 2% of the genome encodes the proteins, and the rest of the RNA transcripts that are not translated into protein are called non-coding RNAs (ncRNAs)[1].

[1] Park EG, Ha H, Lee DH, Kim WR, Lee YJ, Bae WH, Kim HS. Genomic Analyses of Non-Coding RNAs Overlapping Transposable Elements and Its Implication to Human Diseases. Int J Mol Sci. 2022 Aug 11;23(16):8950. doi: 10.3390/ijms23168950

主要非编码RNA的类型：

1. 微小RNA (miRNA)：约1-2%的人类基因组可以产生miRNA。miRNA是短小的RNA片段，通常由21-23个核苷酸组成，它们在细胞中起到调控基因表达的作用。miRNA可以与目标mRNA分子相互作用，从而抑制或促进其翻译，从而影响基因表达。

2. 长链非编码RNA (lncRNA)：lncRNA是一类较长的非编码RNA，它们在人类基因组中占据很大的比例。lncRNA可以参与多种细胞过程，包括基因表达调控、染色体构象的调节和细胞周期控制等。它们的功能非常多样，包括调控相邻基因的表达、转录和剪接。

3. 小核RNA (snRNA)：这些RNA参与在细胞核中的前体mRNA的剪接和修饰，确保成熟的mRNA可以被翻译为蛋白质。

4. 长核RNA (snoRNA)：snoRNA用于修饰其他RNA分子，如rRNA和tRNA，以确保它们的正确功能。
