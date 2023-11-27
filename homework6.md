> _（1）请阐述 RNA-seq 中归一化基因表达值的几种基本计算方法_

参考该教程：https://cloud.tencent.com/developer/article/2227371\
| 方法                                                                                | 描述                                                                                     | 考虑因素           | 使用场景                                                           |
|-------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|--------------------|--------------------------------------------------------------------|
| CPM (counts per million)                                                            | 按照reads总数缩放计数                                                                    | 测序深度           | 同一样本组重复之间的基因计数比较；不适用于样本内比较或差异表达分析 |
| TPM (transcripts per kilobase million)                                              | 每百万读取reads比对的转录本长度 (kb) 计数                                                | 测序深度与基因长度 | 样本内或同一样本组样本之间的基因计数比较；不适用于差异表达分析     |
| RPKM/FPKM (reads/fragments per kilobase of exon per million reads/fragments mapped) | 类似于TPM                                                                                | 测序深度与基因长度 | 样本中基因之间的基因计数比较；不适用于样本比较或差异表达分析       |
| DESeq2’s median of ratios                                                           | 计数除以特定于样本的大小因子，该因子由基因计数相对于每个基因的几何平均值的中位数比率确定 | 测序深度和RNA组成  | 样品之间的基因计数比较和差异表达分析；不适用于样本内比较           |
| EdgeR’s trimmed mean of M values (TMM)                                              | 使用样本之间对数表达比率的加权修剪平均值                                                 | 测序深度和RNA组成  | 样品之间的基因计数比较和差异表达分析；不适用于样本内比较           |

***
> _（2） 根据图片描述，填出对应选项_

1. Standard illumina: the actual raw counts of Gene G is (E.13)
2. Ligation method: the actual raw counts of Gene G is (D.9)
3. dUTPs method: the actual raw counts of Gene G is (A.4)
***
> _3) 通过软件计算，判断给出文件shape02数据是来自哪一种sequencing protocols （strand nonspecific, strand specific - forward, strand specific - reverse)，并选择合适的参数计算shape02的read count matrix，给出AT1G09530基因(PIF3基因)上的counts数目。_

配置docker
```
docker load -i D:\Docker\bioinfo_expmat-3.0.tar.gz
docker run --name=expmat_linux -dt -h expmat_docker --restart unless-stopped -v D:\Docker\expmat_share:/home/test/share bioinfo/expmat:3.0 /bin/bash
docker exec -it expmat_linux /bin/bash
```
通过RseQC软件中的infer_experiment.py命令来确定链特异性
```
/usr/local/bin/infer_experiment.py -r GTF/Arabidopsis_thaliana.TAIR10.34.bed -i bam/Shape02.bam
```
输出结果：
```
Reading reference gene model GTF/Arabidopsis_thaliana.TAIR10.34.bed ... Done
Loading SAM/BAM file ...  Total 200000 usable reads were sampled


This is PairEnd Data
Fraction of reads failed to determine: 0.0315
Fraction of reads explained by "1++,1--,2+-,2-+": 0.4769
Fraction of reads explained by "1+-,1-+,2++,2--": 0.4916
```
从结果中我们可以看到，"1++,1--,2+-,2-+"与"1+-,1-+,2++,2--"的比例几乎相同，有很大的把握认定这个数据是由非链特异性建库得到的。

使用Subread 软件包中的 featureCounts 工具进行基因计数，由于shape02数据是非链特异性建库得到的，所以-s 0 （不考虑方向性）
```
/home/software/subread-2.0.3-source/bin/featureCounts -s 0 -p -t exon -g gene_id -a GTF/Arabidopsis_thaliana.TAIR10.34.gtf -o result/Shape02.featurecounts.exon.txt bam/Shape02.bam
```
打开输出文件Shape02.featurecounts.exon.txt，找到AT1G09530基因(PIF3基因)一行
```
AT1G09530	1;1;1;1;1;1;1;1;1;1;1;1;1;1;1;1;1;1;1;1;1;1;1;1;1;1;1;1;1;1;1;1;1;1;1;1;1;1;1;1;1;1;1	3075768;3075768;3075768;3076401;3076401;3076401;3076459;3076459;3076459;3077173;3077173;3077173;3077173;3077378;3077378;3077378;3077378;3077378;3077378;3078346;3078346;3078346;3078346;3078346;3078346;3078545;3078545;3078545;3078545;3078545;3078545;3078843;3078843;3078843;3078843;3078843;3078843;3078984;3078984;3078984;3078984;3078984;3078984	3075852;3075852;3075852;3077286;3076808;3076748;3076808;3077286;3076748;3077286;3077286;3077286;3077286;3078257;3078257;3078257;3078257;3078257;3078257;3078453;3078453;3078453;3078453;3078453;3078453;3078610;3078610;3078610;3078610;3078610;3078610;3078908;3078908;3078908;3078908;3078908;3078908;3079544;3079544;3079544;3079654;3079654;3079654	+;+;+;+;+;+;+;+;+;+;+;+;+;+;+;+;+;+;+;+;+;+;+;+;+;+;+;+;+;+;+;+;+;+;+;+;+;+;+;+;+;+;+	2762	86
```
结果表明，AT1G09530基因(PIF3基因)上的counts数目为2762

***
> _4) [tumor-transcriptome-demo.tar.gz](https://cloud.tsinghua.edu.cn/d/ad22768345664924b202/files/?p=%2FFiles%2FPART_III%2F2.RNA-seq%2Fexpression_matrix%2Ftumor-transcriptome-demo.tar.gz)提供了结肠癌(COAD)，直肠癌(READ)和食道癌(ESCA)三种癌症各50个样本的bam文件用featureCount计算产生的结果。请大家编写脚本将这些文件中的counts合并到一个矩阵中(行为基因，列为样本), 计算logCPM的Z-score，并用 heatmap 展示，提供代码和heatmap。根据heatmap可视化的结果，你认为这三种癌症中哪两种癌症的转录组是最相似的?_

写python脚本分别提取COAD/READ/ESCA文件夹中所有txt文件的第七列数据，手动整合在一个名为counts的csv文件中，并把相应样品名分别记为COAD1-50，READ1-50，ESCA1-50
```
import os
import pandas as pd

# 指定目录路径，以COAD为例
directory_path = r'D:\# 博士\Tsinghua\课程\生物信息学实践\HW6\tumor-transcriptome-demo\COAD'

# 初始化一个空的DataFrame，用于存储所有文件的第一列和第七列内容
result_df = pd.DataFrame()

# 遍历目录下的所有文件
for idx, filename in enumerate(os.listdir(directory_path)):
    file_path = os.path.join(directory_path, filename)

    # 读取文本文件
    data = pd.read_csv(file_path, delimiter='\t', header=None, comment='#')

    # 提取第一列和第七列
    if idx == 0:
        selected_columns = data.iloc[:, [0, 6]]
    else:
        selected_columns = data.iloc[:, [6]]

    # 将提取的数据添加到结果DataFrame中
    result_df = pd.concat([result_df, selected_columns], axis=1)

# 将结果保存到新的Excel文件
output_excel_path = r'D:\# 博士\Tsinghua\课程\生物信息学实践\HW6\tumor-transcriptome-demo\output_COAD.xlsx'
result_df.to_excel(output_excel_path, index=False, header=False)

print("提取并保存成功！")
```
编写R脚本处理counts.csv文件中的数据, 计算logCPM的Z-score，并用 heatmap 展示
```
# 读取counts.csv文件
file_path <- "counts.csv"
counts_data <- read.csv(file_path, header = TRUE, row.names = 1)

# 计算CPM.matrix
CPM.matrix <- t(1000000 * t(counts_data) / colSums(counts_data))

# 计算log10.CPM.matrix
log10.CPM.matrix <- log10(CPM.matrix + 1)

# 计算z-score
# 计算行均值
row_means <- rowMeans(log10.CPM.matrix)

# 计算行标准差，如果标准差为零，则替代为很小的非零值
row_sds <- apply(log10.CPM.matrix, 1, function(x) {
  sd_value <- sd(x)
  if (sd_value == 0) {
    sd_value <- 1e-10  # 选择一个很小的非零值
  }
  return(sd_value)
})

# 计算z-scores
z.scores <- (log10.CPM.matrix - row_means) / row_sds

# Clip z-scores to -2 and 2
z.scores_clipped <- pmax(pmin(z.scores, 2), -2)

# 使用pheatmap绘制热图，基因太多，设置不显示rownames
library(pheatmap)

pheatmap(z.scores_clipped, 
         color = colorRampPalette(c("blue", "white", "red"))(100),
         main = "Z-Scores Heatmap", show_rownames = FALSE)

```


