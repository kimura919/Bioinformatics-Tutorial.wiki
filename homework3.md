**对于序列MSTRSVSSSSYRRMFGGPGTASRPSSSRSYVTTSTRTYSLGSALRPSTSRSLYASSPGGVYATRSSAVRL:**
> _请使用网页版的 blastp, 将上面的蛋白序列只与 mouse protein database 进行比对， 设置输出结果最多保留10个， E 值最大为 0.5。将操作过程和结果截图，并解释一下 E value和 P value 的实际意义。_

操作过程见HW3_blastOL1.png文件
* 选择全数据库(Non-redundant protein sequences, nr)中的mouse(taxid:10090)，显示序列选定10条，最大E值设置0.5

比对结果见HW3_blastOL2.png文件
* query是70个氨基酸，10个比对结果都匹配到query中第13-70位的58个氨基酸，且10个数据库序列中该58氨基酸是完全一致的，只是10个数据库序列的全长不一致或全长一致但Accession不同
* 10个比对序列Qurey Cover均为58/70=82%；其中有52个氨基酸与query是完全一致的，Indentity均为52/58=89.66%
* S值反应比对序列的相似性，除了第一个序列Vim protein的S值为83.2，其他九条比对序列的S值均为85.5
* P值和E值是S值可靠性的评价，现版本blastp只使用E值；除了第一个序列Vim protein的E值为9e-21，其他九条比对序列的E值均为1e-20
* 尽管10条序列与query的58个氨基酸对比结果完全一致，但第一个序列Vim protein的S值更低，E值更高，这是因为Vim protein有更短的序列长度；如果数据库中的序列比输入序列更长或更短，S值可能受到影响，较长的序列可能会具有更高的得分，因为它们提供了更多的信息来支持匹配。

> _请使用 Bash 脚本编程：将上面的蛋白序列随机打乱生成10个， 然后对这10个序列两两之间进行 blast 比对，输出并解释结果。（请上传bash脚本，注意做好重要code的注释；同时上传一个结果文件用来示例程序输出的结果以及你对这些结果的解释。）_

首先写一个bash脚本，将上面的蛋白序列随机打乱生成10个蛋白序列
```
#!/bin/bash

original_sequence="MSTRSVSSSSYRRMFGGPGTASRPSSSRSYVTTSTRTYSLGSALRPSTSRSLYASSPGGVYATRSSAVRL"

# 创建目录存储fasta文件
mkdir -p HW3_sequences

# 循环生成10个随机序列并保存为fasta文件
for i in {1..10}; do
  # 使用shuf命令随机打乱序列
  shuffled_sequence=$(echo "$original_sequence" | fold -w 1 | shuf | tr -d '\n')

  # 创建fasta格式的文件内容
  fasta_content=">HW3_$i\n$shuffled_sequence"

  # 保存fasta文件
  echo -e "$fasta_content" > "HW3_sequences/HW3_$i.fasta"
done
```
生成的10个蛋白序列为：
```
>HW3_1
RSPRYTRTGSRLSPPSYYASRVTAFVSGMTSGRSSMSSALGGSGYRRSLSSSSAVSALYPRTSTRSSTVT
>HW3_2
AGSSMRSLRVYSLSGTGTRRVRTSSSAASRTMYTYLSPRPSSRSAGPTFYSSSPVALGRSTYSSGRSTVS
>HW3_3
RGSTGSASSSLTYSGTPPSALRAVSSMRYTVLMRAYRSASVSTRSVTSTRSSGLYPTSYSSSPRGGFRRS
>HW3_4
ARYTSTRGAVSSPLSVRSYTYSSPGVLSSSTGSRGARPLSSRMSRSTSYTYSRAALVSFSRTGRPGMSTS
>HW3_5
PLSRYSVSSPTGATPRASSLRSTSGSRRGVYSATASRRSYTALYTSRVFSSLRGSTYSTMVSPSSGRGSM
>HW3_7
TAVYSSSYSVLTYSVVTLGARSASPSGRFSRSTSMAGSSTTRYSLYRTRSGSGLSRSSSPRPTGAMPSRR
>HW3_8
YTSGRMASGFSSSVSRGSVYSSTTLRSPSSRRGLSTYRARVMSTRTGSYPRSPAGPYSAVSSARTSLTLS
>HW3_9
RYYTAMSSRTRMLSSYSLSGRSAGARTVRAFTSSSTGSSTSLVSPVRTVGTPRSSARGSRYSPSSLYSPG
>HW3_10
RSYMVGLGSSSPGASTYSASARSVLSPTYPSSVTYRGTTSMSSRRFRRSAPGVRTTSTASSSGLRLSRSY
```
再写一个bash脚本，将生成的10个蛋白序列两两进行blastp，结果输出到HW3_result.txt文件中
```
#!/bin/bash

# 创建结果文件并清空内容
> HW3_result.txt

# 定义序列文件列表
sequences=("HW3_1.fasta" "HW3_2.fasta" "HW3_3.fasta" "HW3_4.fasta" "HW3_5.fasta" "HW3_6.fasta" "HW3_7.fasta" "HW3_8.fasta" "HW3_9.fasta" "HW3_10.fasta")

# 循环比对序列文件
for ((i = 0; i < ${#sequences[@]}; i++)); do
    for ((j = i + 1; j < ${#sequences[@]}; j++)); do
        seq1="${sequences[i]}"
        seq2="${sequences[j]}"
        output="blastp_${seq1}_${seq2}.txt"

        # 执行blastp比对
        blastp -query "$seq1" -subject "$seq2" -out "$output" -outfmt 6

        # 输出结果到结果文件
        echo "Blastp比对结果 ($seq1 vs $seq2):" >> HW3_result.txt
        cat "$output" >> HW3_result.txt
        echo "-----------------------------------------" >> HW3_result.txt

        # 删除临时比对结果文件
        rm "$output"
    done
done
```
* -outfmt 6 是 BLAST 中的一种输出格式选项，每行表示一个比对的结果，自左向右分别是：\
Query；Subject；Identity；Alignment Length；Mismatches；Gaps；Query Start；Query End；Subject Start；Subject End；E-Value；Bit Score

比对结果见HW3_result.txt文件，我们以"HW3_1.fasta"和 "HW3_2.fasta"的比对结果为例进行解释
```
Blastp比对结果 (HW3_1.fasta vs HW3_2.fasta):
HW3_1	HW3_2	47.059	34	13	1	39	67	12	45	0.005	18.1
HW3_1	HW3_2	40.625	32	18	1	7	37	39	70	0.093	14.6
```
* HW3_1是查询序列；HW3_2是目标序列；
* HW3_1和HW3_2存在两个比对结果，即存在两处相似序列，第一处是HW3_1的39-67位和HW3_2的12-45位，比对序列长度34，相似性为47.059%，13个氨基酸不匹配，插入或缺失出现次数为1，E值为0.005，score为18.1；第二处是HW3_1的7-37位和HW3_2的39-70位，比对序列长度32，相似性为40.625%，18个氨基酸不匹配，插入或缺失出现次数为1，E值为0.093，score为14.6；
* 需注意-outfmt 6 输出的gaps为插入或缺失出现的次数，而不是插入或缺失的实际氨基酸数量，即连续多个氨基酸的缺失只记为1处，比如HW3_1和HW3_2的两个比对结果的gaps都为1，但实际上第一个比对中有5个连续氨基酸的缺失，而第二个比对中有1个氨基酸的缺失。
> _解释blast中除了动态规划（dynamic programming）还利用了什么方法来提高速度，为什么可以提高速度。

通过查询资料，可以找到blast中还采用了以下方法提高速度：
1. 快速查找算法：BLAST使用了一种称为"快速查找"的策略，其核心思想是在比对时，首先找到可能的候选区域，然后再进行详细的比对。这种方法可以大大减少比对的搜索空间，提高速度。BLAST使用了一种叫做“分割和征服”的技术，将查询序列和数据库序列分成较小的片段，然后在这些片段之间进行快速的比对。这减少了不必要的计算量，加速了搜索。
2. 滑动窗口技术：BLAST使用滑动窗口技术，通过将窗口滑过查询序列和数据库序列，检测局部匹配，以识别潜在的比对位置。这种方法允许 BLAST 只在可能的匹配区域内执行详细的动态规划，而不必在整个序列上执行。
3. 字典树（Hashing）：BLAST使用了一种预处理技术，将数据库序列分割成较小的片段，然后构建一个字典树或哈希表，以快速查找查询序列中的子序列是否在数据库中出现。这减少了不必要的比对操作，提高了搜索速度。
4. 统计显著性筛选：BLAST还利用统计方法来筛选比对结果，排除掉那些不够显著的比对，从而降低了计算负担。这包括使用 E 值（期望值）来判断比对的统计显著性，以便忽略那些不够可靠的比对。
> _我们常见的PAM250有如下图所示的两种（一种对称、一种不对称），请阅读一下 "Symmetry of the PAM matrices" @ [wikipedia](https://en.wikipedia.org/wiki/Point_accepted_mutation#Symmetry_of_the_PAM_matrices)，再利用Google/wikipedia等工具查阅更多资料，然后总结和解释一下这两种（对称和不对称）PAM250不一样的原因及其在应用上的不同。_

* 对称的PAM250矩阵是通过从蛋白质比对数据中推导出来的，该数据集包含了所有可能的单个氨基酸突变。对称的意思是，如果在比对中考虑了一个氨基酸突变（例如从A到B），那么同样的分值也适用于反向的突变（从B到A）。**对称的PAM250矩阵通常用于全局序列比对**，例如Smith-Waterman算法或Needleman-Wunsch算法。这是因为全局比对需要考虑从序列的起始点到终点的所有可能比对，因此对称的矩阵提供了适合这种情况的比对分值。

* 不对称的PAM250矩阵是通过从蛋白质结构信息中推导出来的。这个矩阵不同于对称的版本，因为它将突变从一个氨基酸到另一个氨基酸的分值与反向突变（从另一个氨基酸到第一个氨基酸）的分值区别对待。这是因为在蛋白质结构中，不同的氨基酸之间可能具有不同的相互作用和物理性质。**不对称的PAM250矩阵通常用于局部序列比对**，例如BLAST。局部比对是寻找两个序列中的一个片段与另一个片段的相似性，因此不对称的矩阵更适合描述这种情况下的相似性。

* 总的来说，不对称的PAM250更侧重于描述蛋白质结构中的生物学特性，因此适用于局部比对，其中重点是找到相似的功能域或结构域。对称的PAM250更侧重于全局比对，它在全序列比对中提供了一种更一般的方法，用于比较整个蛋白质序列的相似性。





