# 2.2.Practice Guide
## 1)准备：了解基因组注释文件
## 2)开始正式练习：Linux命令练习
### step0.准备: 解压缩.gtf的文件
### step1.查看文件基本信息
```
docker exec -it yuxinyu_linux bash
cd linux/
ls
gunzip 1.gtf.gz
less 1.gtf
:q 
```
输出结果；
```
IV      ensembl gene    1802    2953    .       +       .       gene_id "YDL248W"; gene_version "1"; gene_name "COS7"; gene_source "ensembl"; gene_biotype "protein_coding";
IV      ensembl transcript      1802    2953    .       +       .       gene_id "YDL248W"; gene_version "1"; transcript_id "YDL248W"; transcript_version "1"; gene_name "COS7"; gene_source "ensembl"; gene_biotype "protein_coding"; transcript_name "COS7"; transcript_source "ensembl"; transcript_biotype "protein_coding";
IV      ensembl exon    1802    2953    .       +       .       gene_id "YDL248W"; gene_version "1"; transcript_id "YDL248W"; transcript_version "1"; exon_number "1"; gene_name "COS7"; gene_source "ensembl"; gene_biotype "protein_coding"; transcript_name "COS7"; transcript_source "ensembl"; transcript_biotype "protein_coding"; exon_id "YDL248W.1"; exon_version "1";
IV      ensembl CDS     1802    2950    .       +       0       gene_id "YDL248W"; gene_version "1"; transcript_id "YDL248W"; transcript_version "1"; exon_number "1"; gene_name "COS7"; gene_source "ensembl"; gene_biotype "protein_coding"; transcript_name "COS7"; transcript_source "ensembl"; transcript_biotype "protein_coding"; protein_id "YDL248W"; protein_version "1";
IV      ensembl start_codon     1802    1804    .       +       0       gene_id "YDL248W"; gene_version "1"; transcript_id "YDL248W"; transcript_version "1"; exon_number "1"; gene_name "COS7"; gene_source "ensembl"; gene_biotype "protein_coding"; transcript_name "COS7"; transcript_source "ensembl"; transcript_biotype "protein_coding";
IV      ensembl stop_codon      2951    2953    .       +       0       gene_id "YDL248W"; gene_version "1"; transcript_id "YDL248W"; transcript_version "1"; exon_number "1"; gene_name "COS7"; gene_source "ensembl"; gene_biotype "protein_coding"; transcript_name "COS7"; transcript_source "ensembl"; transcript_biotype "protein_coding";
IV      ensembl gene    3762    3836    .       +       .       gene_id "YDL247W-A"; gene_version "1"; gene_source "ensembl"; gene_biotype "protein_coding";
IV      ensembl transcript      3762    3836    .       +       .       gene_id "YDL247W-A"; gene_version "1"; transcript_id "YDL247W-A"; transcript_version "1"; gene_source "ensembl"; gene_biotype "protein_coding"; transcript_name "YDL247W-A"; transcript_source "ensembl"; transcript_biotype "protein_coding";
```
**排除comment line**\
`grep -v "^#" 1.gtf | grep -v '^$' | wc -l`
+ -v 表示反向匹配，^#表示以#字符开头的模式。-v "^#" 即**找到不以#开头的行**
+ '^$' 表示一个空白行的模式

**过滤空白空行**\
可以通过cat/grep实现（grep 主要用于简单的文本搜索和筛选任务，而 awk 更适用于复杂的文本处理和转换任务）\
`cat 1.gtf | awk '$0!~/^\s*$/{print}' | head -10`
+ $0：表示当前输入的整行文本\
+ !~：表示不匹配\
+ /^\s*$/：这是一个正则表达式，它匹配空白行（只包含空格或制表符的行），^ 表示行的开始，$ 表示行的结束，\s* 表示匹配任意数量的空白字符（包括零个）

**`grep -v '^\s*$' 1.gtf | head -10`**
+ 使用不同的命令工具：
第一个命令使用了 awk 和 head 两个命令。
第二个命令只使用了 grep 和 head 命令。
+ 命令的执行流程：
第一个命令首先使用 cat 命令将文件 "1.gtf" 的内容输出，然后使用 awk 命令过滤掉空白行，并最后使用 head 命令显示前10行。
第二个命令直接使用 grep 命令来过滤掉空白行，然后使用 head 命令显示前10行。
+ 命令的简洁性：
第一个命令相对较长，因为它需要三个命令（cat、awk 和 head）的组合来完成任务。
第二个命令相对较短，因为它仅使用了两个命令（grep 和 head）。
+ 效果：
两个命令的最终效果相同，都会显示文件 "1.gtf" 中的前10行非空白行内容。
### step2.数据提取
#### step2.1 筛选特定的列
```
cat 1.gtf | awk ' { print , ,  } ' | head
cat 1.gtf | cut -f 1,2,3 | head
cut -f 1,3,4,5 1.gtf | head
```
+ 第一个命令使用 awk，允许进行更复杂的文本处理，而不仅仅是字段提取。可以在 awk 中添加条件、计算、过滤等操作，使其更灵活。
+ 第二个命令使用 cut，主要用于字段提取，-f 1,2,3选项指定了要保留的字段（列）。cut不具备 awk 那样的文本处理功能，因此在处理需要更复杂操作的情况下，可能会限制功能。
+ 第一个命令使用了 cat 命令来显示文件内容，而第三个命令直接处理文件内容。在实际使用中，两者的效果几乎是相同的。

#### step2.2 筛选特定的行
`cat 1.gtf | awk '$3 =="gene" { print $1, $3, $9 } ' | head`
+ 提取第三列是gene的行

`cat 1.gtf | awk 'NR>=1 && NR<=3 { print }'`
+ 提取前三列，NR 表示行号，NR>=1 && NR<=3 表示只打印行号在1到3之间的行，从而实现筛选前3行的效果。
### step3.提取和计算特定的feature
#### step3.1 提取并统计featrue类型**\
`grep -v '^#' 1.gtf |awk '{print $3}'| sort | uniq -c  #提取并计数有多少类feature`
+ 使用 uniq -c 命令，它会统计并显示每个特征类型的出现次数，并在每个特征类型前面显示计数值。

输出结果：
```
   7050 CDS
   7553 exon
   7126 gene
   6700 start_codon
   6692 stop_codon
   7126 transcript
```
#### step3.2 计算特定feature特征长度
**输出所有特征的长度**\
`cat 1.gtf | awk ' { print $3, $5-$4 + 1 } ' | head `
+ 第5列的数值减去第4列的数值后+1，即得到特征feature的长度
+ gff/gtf文件的坐标从1开始，范围为闭区间 (我们之后会遇到的bed文件坐标从0开始，范围左闭右开)

输出结果：
```
gene 1152
transcript 1152
exon 1152
CDS 1149
start_codon 3
```
**计算所有CDS的总长度**
```
cat 1.gtf | awk 'BEGIN{size=0;}$3 =="CDS"{ len=$5-$4 + 1; size += len; print "Size:", size } ' | tail -n 1
cat 1.gtf | awk 'BEGIN{L=0;}$3 =="CDS"{L+=$5-$4 + 1;}END{print L;}'
cat 1.gtf | awk '$3 =="CDS"{L+=$5-$4 + 1;}END{print L;}'
```
+ 第一个命令在 BEGIN 部分初始化了一个变量 size，并将其初始值设置为0。然后，它在每一行中查找第3列（特征类型）是否为 "CDS"，如果是，则计算 CDS 的长度（第5列减去第4列再加1），并将结果累加到 size 变量中。最后，每次计算后都会输出当前的 size 值以及 "Size:" 字符串，但由于此命令在每行都输出，所以最后使用 tail -n 1 来只保留最后一行输出。
+ 第二个命令在 BEGIN 部分初始化了一个变量 L，并将其初始值设置为0。然后，它在每一行中查找第3列是否为 "CDS"，如果是，则计算 CDS 的长度（第5列减去第4列再加1），并将结果累加到 L 变量中。最后，在处理完所有行之后（END 部分），它输出了 L 变量的值，即 CDS 的长度总和。
+ 第三个命令与第二个命令相似，但省略了 BEGIN 部分的变量初始化，直接在第一次遇到 "CDS" 特征时开始计算。它在每一行中查找第3列是否为 "CDS"，如果是，则计算 CDS 的长度（第5列减去第4列再加1），并将结果累加到 L 变量中。最后，在处理完所有行之后（END 部分），它输出了 L 变量的值，即 CDS 的长度总和。
+ 第二个和第三个命令分别在 BEGIN 部分初始化变量和直接开始计算，但它们都只输出最终的长度总和。

输出结果均为：
```
9030648
```
**计算1号染色体cds的平均长度**\
`awk 'BEGIN  {s = 0;line = 0;}$3 =="CDS" && $1 =="I"{ s += $5-$4+1;line += 1}END {print "mean="s/line}' 1.gtf`
+ awk既可从pipe中读取输入，也可从文件中读取输入
+ BEGIN {s = 0; line = 0;}: 这是一个BEGIN块，在处理文本之前执行。它初始化了两个变量s和line，分别用于计算总长度和行数。s用于累积CDS（Coding Sequence）的长度，line用于计算符合条件的行数。
+ $3 =="CDS" && $1 =="I": 这是一个条件语句，用于筛选文本行。它检查第3列是否等于"CDS"，并且第1列是否等于"I"。如果两个条件都满足，那么这一行就被选中进行处理。
+ { s += $5-$4+1; line += 1 }: 如果条件满足，就会执行这个块。它计算CDS的长度，并将其累积到变量s中，同时增加line的值以记录符合条件的行数。这里假设第4列和第5列分别包含CDS的起始和终止位置。
+ END {print "mean="s/line}': 这是一个END块，在处理文本后执行。它计算CDS的平均长度（总长度除以行数），然后将结果打印出来，以"mean="作为前缀。

输出结果：
```
mean=1239.52
```
#### step3.3 分离并提取基因名字
`cat 1.gtf | awk '$3 == "gene"{split($10,x,";");name = x[1];gsub("\"", "", name);print name,$5-$4+1}' | head`
+ split($10, x, ";"): 这一行将第10列的内容按分号(;)分割成一个名为x的数组。
+ name = x[1]: 这一行将数组x的第一个元素（通常包含基因名称的信息）赋值给名为name的变量。
+ gsub("\"", "", name): 使用gsub函数将name中的双引号(")替换为空字符串，以去除基因名称中的引号。

输出结果：
```
YDL248W 1152
YDL247W-A 75
YDL247W 1830
YDL246C 1074
YDL245C 1704
YDL244W 1023
YDL243C 990
YDL242W 354
YDL241W 372
YDL240C-A 138
```
### step4.提取数据并存入新文件
#### step4.1 提取数据存入txt文件示范
`grep exon 1.gtf | awk '{print -+1}' | sort -n | tail -3 > 1.txt`
+ sort -n：这个部分使用sort命令对计算出的长度进行数值排序，其中-n选项表示按数值大小排序，而不是按字典顺序。
+ 输入命令 less 1.txt可进入vi一般模式界面显示输出结果;在英文输入法状态下按:q或:wq可以退回到终端shell窗口（wq是保存退出）。
#### step4.2 可执行文件编辑示范
```
vi run.sh
#!/bin/bash 
grep exon *.gtf | awk '{print $5-$4+1}' | sort -n | tail -3
chmod u+x run.sh
./run.sh
```
+ 按 i 键切换至insert模式
+ #!/bin/bash告诉操作系统用/bin/bash作为解释器来运行脚本
由于我们加上了#!/bin/bash一行，操作系统会用/bin/bash来运行脚本 如果没有给run.sh可执行的权限，运行./run.sh会提示permission denied 但是如果手动指定解释器，使用bash run.sh，也是可以正常运行的

# 课后作业
1. 列出1.gtf文件中 XI 号染色体上的后 10 个 CDS （按照每个CDS终止位置的基因组坐标进行sort）。
```
cat 1.gtf | awk '$1 == "XI" && $3 == "CDS" { print $0 }' | sort -k5,5n | tail -n 10
```
输出结果：
```
XI      ensembl CDS     631152  632798  .       +       0       gene_id "YKR097W"; gene_version "1"; transcript_id "YKR097W"; transcript_version "1"; exon_number "1"; gene_name "PCK1"; gene_source "ensembl"; gene_biotype "protein_coding"; transcript_name "PCK1"; transcript_source "ensembl"; transcript_biotype "protein_coding"; protein_id "YKR097W"; protein_version "1";
XI      ensembl CDS     633029  635179  .       -       0       gene_id "YKR098C"; gene_version "1"; transcript_id "YKR098C"; transcript_version "1"; exon_number "1"; gene_name "UBP11"; gene_source "ensembl"; gene_biotype "protein_coding"; transcript_name "UBP11"; transcript_source "ensembl"; transcript_biotype "protein_coding"; protein_id "YKR098C"; protein_version "1";
XI      ensembl CDS     635851  638283  .       +       0       gene_id "YKR099W"; gene_version "1"; transcript_id "YKR099W"; transcript_version "1"; exon_number "1"; gene_name "BAS1"; gene_source "ensembl"; gene_biotype "protein_coding"; transcript_name "BAS1"; transcript_source "ensembl"; transcript_biotype "protein_coding"; protein_id "YKR099W"; protein_version "1";
XI      ensembl CDS     638904  639968  .       -       0       gene_id "YKR100C"; gene_version "1"; transcript_id "YKR100C"; transcript_version "1"; exon_number "1"; gene_name "SKG1"; gene_source "ensembl"; gene_biotype "protein_coding"; transcript_name "SKG1"; transcript_source "ensembl"; transcript_biotype "protein_coding"; protein_id "YKR100C"; protein_version "1";
XI      ensembl CDS     640540  642501  .       +       0       gene_id "YKR101W"; gene_version "1"; transcript_id "YKR101W"; transcript_version "1"; exon_number "1"; gene_name "SIR1"; gene_source "ensembl"; gene_biotype "protein_coding"; transcript_name "SIR1"; transcript_source "ensembl"; transcript_biotype "protein_coding"; protein_id "YKR101W"; protein_version "1";
XI      ensembl CDS     646356  649862  .       +       0       gene_id "YKR102W"; gene_version "1"; transcript_id "YKR102W"; transcript_version "1"; exon_number "1"; gene_name "FLO10"; gene_source "ensembl"; gene_biotype "protein_coding"; transcript_name "FLO10"; transcript_source "ensembl"; transcript_biotype "protein_coding"; protein_id "YKR102W"; protein_version "1";
XI      ensembl CDS     653080  656733  .       +       0       gene_id "YKR103W"; gene_version "1"; transcript_id "YKR103W"; transcript_version "1"; exon_number "1"; gene_name "NFT1"; gene_source "ensembl"; gene_biotype "protein_coding"; transcript_name "NFT1"; transcript_source "ensembl"; transcript_biotype "protein_coding"; protein_id "YKR103W"; protein_version "1";
XI      ensembl CDS     656836  657753  .       +       0       gene_id "YKR104W"; gene_version "1"; transcript_id "YKR104W"; transcript_version "1"; exon_number "1"; gene_source "ensembl"; gene_biotype "protein_coding"; transcript_name "YKR104W"; transcript_source "ensembl"; transcript_biotype "protein_coding"; protein_id "YKR104W"; protein_version "1";
XI      ensembl CDS     658719  660464  .       -       0       gene_id "YKR105C"; gene_version "1"; transcript_id "YKR105C"; transcript_version "1"; exon_number "1"; gene_name "VBA5"; gene_source "ensembl"; gene_biotype "protein_coding"; transcript_name "VBA5"; transcript_source "ensembl"; transcript_biotype "protein_coding"; protein_id "YKR105C"; protein_version "1";
XI      ensembl CDS     661442  663286  .       +       0       gene_id "YKR106W"; gene_version "1"; transcript_id "YKR106W"; transcript_version "1"; exon_number "1"; gene_name "GEX2"; gene_source "ensembl"; gene_biotype "protein_coding"; transcript_name "GEX2"; transcript_source "ensembl"; transcript_biotype "protein_coding"; protein_id "YKR106W"; protein_version "1";
```
2. 统计 IV 号染色体上各类 feature （1.gtf文件的第3列，有些注释文件中还应同时考虑第2列） 的数目，并按升序排列。
```
cat 1.gtf | awk '$1 == "IV" { print $3 }' | sort | uniq -c | sort -k1,1n
```
输出结果：
```
    853 start_codon
    853 stop_codon
    886 gene
    886 transcript
    895 CDS
    933 exon
```
3. 寻找不在 IV 号染色体上的所有负链上的基因中最长的2条 CDS 序列，输出他们的长度。
```
cat 1.gtf | awk '$1 != "IV" && $7 == "-" && $3 == "CDS" { print $5 - $4 + 1 }' | sort -k1,1nr | head -n 2
```
输出结果：
```
14730
12276
```
4. 寻找 XV 号染色体上长度最长的5条基因，并输出基因 id 及对应的长度。
```
cat 1.gtf | awk '$1 == "XV" && $3 == "gene" { print $10, $5 - $4 + 1 }' | sort -k2,2nr | head -n 5
```
输出结果：
```
"YOL081W"; 9240
"YOR396W"; 5391
"YOR192C-B"; 5314
"YOR343W-B"; 5314
"YOL103W-B"; 5269
```
5. 统计1.gtf列数
```
cat 1.gtf | awk -F '\t' '!/^#/ && NF > 0 {print NF; exit}'
```
输出结果：
```
9
```