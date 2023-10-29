
***

> _1. 请阐述bowtie中利用了 BWT 的什么性质提高了运算速度？并通过哪些策略优化了对内存的需求？_

Bowtie是一种广泛用于高通量测序数据分析的工具，它利用Burrows-Wheeler Transform（BWT）来提高运算速度和优化内存使用。BWT是一种字符串压缩算法，它通过重新排列字符串中的字符，将相似字符放在一起，从而创建一个新的字符串，以便更有效地进行搜索和匹配。Bowtie 利用BWT的性质来提高运算速度，并通过一些策略来降低对内存的需求：
* 精确匹配和非精确匹配：Bowtie使用BWT来执行DNA序列的精确匹配。对于精确匹配，Bowtie能够迅速定位和识别相应的DNA片段，而不需要逐个字符进行比对。这大大提高了匹配速度。

* 索引：Bowtie首先对参考基因组进行BWT压缩，然后创建索引，以便快速查找匹配项。索引通常包括包含位置信息的数据结构，这样可以快速定位匹配项，而无需遍历整个基因组。这降低了内存需求，并提高了运算速度。

* 回溯：Bowtie采用一种回溯策略，只在匹配位置周围的有限范围内进行比对，而不是全局比对。这减小了内存需求，特别是在寻找多个匹配项时。

* 剪枝和贪心算法：Bowtie采用了一些剪枝策略和贪心算法，以减少搜索空间和计算复杂度。这有助于提高匹配速度和降低内存需求。

* 空间压缩：Bowtie可以采用不同的空间压缩技术来减小内存占用，如使用较小的数据类型存储索引信息，以及使用压缩编码来存储匹配结果。

***


> _2. 用bowtie将 THA2.fa mapping 到 BowtieIndex/YeastGenome 上，得到 THA2.sam，统计mapping到不同染色体上的reads数量(即统计每条染色体都map上了多少条reads)。_

最初我们使用最严格的mapping条件，允许0错配，不超过1处mapping位置
```
bowtie -v 0 -m 1 --best --strata BowtieIndex/YeastGenome -f THA2.fa -S THA2.sam
```
输出结果：
```
# reads processed: 1250
# reads with at least one reported alignment: 122 (9.76%)
# reads that failed to align: 1114 (89.12%)
# reads with alignments suppressed due to -m: 14 (1.12%)
Reported 122 alignments to 1 output stream(s)
```
1250条reads中只有122条可以mapping上

进而我们放宽了mapping条件，允许1错配，不超过1处mapping位置
```
bowtie -v 1 -m 1 --best --strata BowtieIndex/YeastGenome -f THA2.fa -S THA2.sam
```
输出结果：
```
# reads processed: 1250
# reads with at least one reported alignment: 1026 (82.08%)
# reads that failed to align: 136 (10.88%)
# reads with alignments suppressed due to -m: 88 (7.04%)
Reported 1026 alignments to 1 output stream(s)
```
1250条reads中有1026条符合mapping条件，224条不符合mapping条件，包括136条存在超过1处错配，88条在允许1错配的条件下有大于1处mapping位置

我们对1026条mapping上的reads进行分析，统计mapping到不同染色体上的reads数量：
```
samtools view -S THA2.sam | cut -f 3 | sort | uniq -c
```
输出结果：
```
    224 *
     15 chrI
     48 chrII
     14 chrIII
    175 chrIV
     23 chrIX
      8 chrmt
     31 chrV
     16 chrVI
    115 chrVII
     53 chrVIII
     68 chrX
     53 chrXI
    129 chrXII
     56 chrXIII
     55 chrXIV
     93 chrXV
     74 chrXVI
```
*代表前面224条不符合mapping条件的reads（包括136条存在超过1处错配和88条大于1处mapping位置的reads)

***

> _3. 查阅资料，回答以下问题：_

> _3.1 什么是sam/bam文件中的"CIGAR string"? 它包含了什么信息?_

在SAM文件和其二进制形式BAM文件中，CIGAR字符串（Compact Idiosyncratic Gapped Alignment Report）用于描述比对序列（read）和参考序列之间的匹配信息和插入/删除（indel）信息。CIGAR字符串是一个文本字符串，包含了多个操作符和数字，每个操作符表示一种操作类型，而数字表示该操作的长度。CIGAR字符串的主要作用是紧凑地编码比对的信息，使得SAM/BAM文件可以更加高效地存储和传输比对数据。

CIGAR字符串由以下操作符组成：
M：匹配（Match），表示read的碱基与参考序列的碱基匹配。数字表示匹配的长度。\
I：插入（Insertion），表示read中有插入的碱基。数字表示插入的长度。\
D：删除（Deletion），表示read中有缺失的碱基。数字表示缺失的长度。\
N：跳过（Skipped region），表示read中的碱基与参考序列中的一段区域不匹配。数字表示跳过区域的长度。\
S：软剪切（Soft clipping），表示read的一部分被剪切掉了，但这部分仍然可以与参考序列匹配。数字表示剪切的长度。\
H：硬剪切（Hard clipping），表示read的一部分被完全剪切掉，不再用于比对。数字表示剪切的长度。\
P：伪引物（Padding），表示在比对中引入的填充（通常是对齐的一部分，但不涉及碱基）。数字表示填充的长度。\
=：匹配（Match），与M相同，表示read和参考序列的碱基匹配。\
X：错配（Mismatch），表示read和参考序列的碱基错配。数字表示错配的长度。

例如，10M2D5M 表示read的10个碱基与参考序列的10个碱基匹配，然后有2个删除，接着又有5个碱基与参考序列匹配。

> _3.2 "soft clip"的含义是什么，在CIGAR string中如何表示？_


"Soft clipping" 是在比对中的一种操作，它表示read的一部分被剪切（clipped）掉，但这部分仍然可以与参考序列匹配。Soft clipping通常用于处理read的一部分在比对中不适合匹配到参考序列的情况，例如，read的末端可能包含质量较低或不可靠的碱基，或者包含了未知的序列。

在CIGAR字符串中，"soft clip" 操作由操作符 S 来表示。操作符 S 后面的数字表示被剪切的碱基的数量。例如，5S 表示read的前面5个碱基被soft clip，即它们不参与比对。Soft clipping允许保留read的信息，但在比对结果中，被soft clip的部分通常不会被考虑在内。

Soft clipping在以下情况下常常使用：

末端质量差：如果read的末端质量较低，软剪切可以去除不可靠的部分，以提高比对的准确性。\
适应参考序列：当read的末端包含未知序列或未知的适应序列时，可以使用软剪切来允许这些未知序列的存在，同时保持可比性。\
软剪切在SAM/BAM文件中的CIGAR字符串中提供了有关哪些部分的read被剪切的信息，这对于后续的数据分析和可视化非常有用。

> _3.3 什么是reads的mapping quality? 它反映了什么样的信息?_


"Mapping quality"（映射质量）是指比对（mapping）过程中，为reads（测序片段）分配的一个质量分数，通常以整数形式表示。Mapping quality反映了比对算法对于给定read在参考基因组上的匹配的可信度或置信度。它提供了有关比对结果可靠性的信息，包括：

* 唯一性：Mapping quality可以反映一个read是否与参考基因组上的唯一位置匹配。较高的mapping quality通常表示更有可能是唯一的匹配，而较低的mapping quality可能表示有多个潜在的匹配位置。

* 准确性：Mapping quality也可以反映比对的准确性。较高的mapping quality表示比对的准确性更高，较低的mapping quality可能表示有些部分的read与参考序列不太匹配。

* 可信度：Mapping quality指示了在比对中考虑的不确定性。较高的mapping quality表示比对是相对可信的，而较低的mapping quality可能表示比对是不太可信的。

Mapping quality通常是通过考虑比对算法的不确定性、read的质量、比对位置的唯一性等因素来计算的。较高的mapping quality通常与可靠的、唯一的比对结果相关联，而较低的mapping quality可能与多义性比对、read质量较差或者其他不确定因素相关。

在SAM/BAM格式中，每个比对记录都包括一个MAPQ字段，表示该比对的mapping quality分数。分数的范围通常是0到60，其中0表示最低的可信度，60表示最高的可信度。这个字段对于过滤比对结果、评估比对的可靠性以及后续的数据分析非常有用。高质量的比对通常在进一步的分析中更可靠，而低质量的比对可能需要额外的谨慎处理。

> _3.4 仅根据sam/bam文件的信息，能否推断出read mapping到的区域对应的参考基因组序列? (提示:参考https://samtools.github.io/hts-specs/SAMtags.pdf中对于MD tag的介绍)_

基于SAM/BAM文件中可用的信息，并不总是能够直接推断出读取映射到的确切参考基因组序列。SAM/BAM文件包含有关读取的对齐位置(例如，引用序列名称和位置)和CIGAR字符串的信息，该字符串描述了读取如何与引用对齐。但是，这些文件本身并不提供完整的引用序列。要确定实际的参考序列，需要参考在比对过程中使用的参考基因组数据库或文件。

***

> _4. 软件安装和资源文件的下载也是生物信息学实践中的重要步骤。请自行安装教程中未涉及的[bwa](https://github.com/lh3/bwa)软件，从[UCSC Genome Browser](https://hgdownload.soe.ucsc.edu/downloads.html)下载Yeast (S. cerevisiae, sacCer3)基因组序列。使用bwa对Yeast基因组sacCer3.fa建立索引，并利用bwa将THA2.fa，mapping到Yeast参考基因组上，并进一步转化输出得到THA2-bwa.sam文件。_

```
# 新建bwa工作目录
mkdir bwa_work

# 安装bwa
wget -O- http://sourceforge.net/projects/bio-bwa/files/bwakit/bwakit-0.7.12_x64-linux.tar.bz2/download | bzip2 -d | tar xf -

wget http://superb-sea2.dl.sourceforge.net/project/bio-bwa/bwa-0.7.12.tar.bz2
tar jxf bwa-0.7.12.tar.bz2
cd bwa-0.7.12
make

# 下载sacCer3.fa，通过share路径转移到bwa工作目录下，使用bwa进行mapping
mv share/sacCer3.fa.gz bwa_work/
cd bwa_work/
gzip -d sacCer3.fa.gz
bwa.kit/bwa index sacCer3.fa

cp mapping/THA2.fa bwa_work/
seqtk seq THA2.fa -F  "J" > THA2.fq
mv share/THA2.fq bwa_work/

bwa.kit/run-bwamem -R '@RG\tID:sample1\tSM:sample1\tPL:illumina' sacCer3.fa THA2.fa > THA2-bwa.sam

bwa.kit/run-bwamem -o out -H sacCer3.fa THA2.fa | sh
bwa.kit/run-bwamem -o THA2-bwa.sam -H sacCer3.fa THA2.fa | sh
bwa.kit/run-bwamem sacCer3.fa THA2.fa > THA2-bwa.sam
```

***

> _利用Genome Browser浏览 [1.Mapping的 Homework](https://github.com/teaching/part-iii.-ngs-data-analyses/1.mapping#6-homework) 得到的sam/bam文件，并仿照上文中的 examples截图展示一个 gene的区域。_







