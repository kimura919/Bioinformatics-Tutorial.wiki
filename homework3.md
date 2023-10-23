**对于序列MSTRSVSSSSYRRMFGGPGTASRPSSSRSYVTTSTRTYSLGSALRPSTSRSLYASSPGGVYATRSSAVRL:**
> _请使用网页版的 blastp, 将上面的蛋白序列只与 mouse protein database 进行比对， 设置输出结果最多保留10个， E 值最大为 0.5。将操作过程和结果截图，并解释一下 E value和 P value 的实际意义。_

操作过程见HW3_blastOL1.png文件；比对结果见HW3_blastOL2.png文件\
* query是70个氨基酸，10个比对结果都匹配到query的13-70位的58个氨基酸，所以10个比对序列Qurey Cover均为58/70=82%
* 其中52个匹配氨基酸，6个比对错误，所以Identities=52/58=90%；6个对比错误中3个是类似氨基酸，Positives=（58-6+3）/58=94%\
Gaps：插入或缺失。用"—"来表示。0个插入或缺失，Gaps=0/58=0%

Score 比对得分，如果序列匹配上得分，不一样，减分，分值越高，两个序列相似性越高

E值就是S值可靠性的评价。它表明在随机的情况下，其它序列与目标序列相似度要大于S值的可能性。所以它的分值越低越好。
E Value 值越小，越可信，相对的一个统计值。这与你所使用的数据库大小有关
E值的经验解释如下。如果e<1e-50（或1×10-50），那么数据库匹配应该是同源关系的结果，这是一个非常高的置信度。如果e介于0.01和1e-50之间，则可以将匹配视为同源性的结果。如果e介于0.01和10之间，则认为匹配不重要，但可能暗示存在暂时的远程同源关系。需要额外的证据来确认暂时的关系。如果e>10，考虑中的序列要么不相关，要么通过极远的关系相关，这些关系低于当前方法的检测极限。
由于e值受数据库大小的比例影响，一个明显的问题是，随着数据库的增长，给定序列匹配的e值也会增加。由于两个序列之间真正的进化关系保持不变，随着数据库的增长，序列匹配的可信度降低意味着随着数据库的扩大，人们可能会“失去”先前检测到的同系物。

p值：取决于查询和db长度，但我认为小于10^-5的p值表示一个关系。

E值的计算：
E=Kmn(e-lambda*S)
其中，K和lambda与数据库和算法有关，是个常量；m代表目标序列的长度，n代表数据库的大小，S就是前面提到的S值。
通常来讲，我们认为E值小于10-5就是比较可性的S值结果。我们可以想象，相同的数据库，E=0.001时如果有1000条都有机会S值比现在这个要高的话，那么不E设置为10-6时可能就会只得到一条结果，就是S值最可靠的那个。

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
> _解释blast 中除了动态规划（dynamic programming）还利用了什么方法来提高速度，为什么可以提高速度。_
1. 快速查找算法：BLAST使用了一种称为"快速查找"的策略，其核心思想是在比对时，首先找到可能的候选区域，然后再进行详细的比对。这种方法可以大大减少比对的搜索空间，提高速度。BLAST使用了一种叫做“分割和征服”的技术，将查询序列和数据库序列分成较小的片段，然后在这些片段之间进行快速的比对。这减少了不必要的计算量，加速了搜索。
2. 滑动窗口技术：BLAST使用滑动窗口技术，通过将窗口滑过查询序列和数据库序列，检测局部匹配，以识别潜在的比对位置。这种方法允许 BLAST 只在可能的匹配区域内执行详细的动态规划，而不必在整个序列上执行。
3. 字典树（Hashing）：BLAST使用了一种预处理技术，将数据库序列分割成较小的片段，然后构建一个字典树或哈希表，以快速查找查询序列中的子序列是否在数据库中出现。这减少了不必要的比对操作，提高了搜索速度。
4. 统计显著性筛选：BLAST还利用统计方法来筛选比对结果，排除掉那些不够显著的比对，从而降低了计算负担。这包括使用 E 值（期望值）来判断比对的统计显著性，以便忽略那些不够可靠的比对。
> _我们常见的PAM250有如下图所示的两种（一种对称、一种不对称），请阅读一下 "Symmetry of the PAM matrices" @ [wikipedia](https://en.wikipedia.org/wiki/Point_accepted_mutation#Symmetry_of_the_PAM_matrices)，再利用Google/wikipedia等工具查阅更多资料，然后总结和解释一下这两种（对称和不对称）PAM250不一样的原因及其在应用上的不同。_





