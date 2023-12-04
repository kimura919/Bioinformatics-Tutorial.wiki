
# HW7

> _什么是Multiple test correction? 并解释 q value(很多时候也叫FDR) 和 p value 的差别。_

### 检验，多重检验

参考资料：[统计笔记_余光创](https://guangchuangyu.github.io/statistics_notes/section-8.html);  [多重检验校正_沈文龙博客](https://wenlongshen.github.io/2017/03/12/Multiple-Testing-Correction/);  [Benjamini-Hochberg方法如何控制FDR](https://zhuanlan.zhihu.com/p/342425585)

组学研究，实际把生命科学带入了大数据时代，对统计学的要求越来越高。面对一个又一个的样本，一个接一个的实验，万一科学假设太离谱，或者手抖做的糙，怎么能知道数据结果是不是碰巧成功的？为此，p值频频出现在各种组学数据分析中，RNA-seq、ChIP、GWAS等等等等，研究者最关注的都是p<0.05。看似美好的背后，却最容易忽略一个事实：p值是针对单次实验做假设检验，而组学数据往往是同时进行多次检验。比如RNA-seq寻找差异表达的基因，实际上进行的假设检验是：基因A是否有差异？基因B是否有差异？基因C是否有差异？

如果取0.05作为p的阈值，大概每20次实验就能得到一个具有显著性差异的结果，换句话讲，即便所有的实验结果实际上都是非显著的，但你依然有64.15%的可能性“观测”到至少一个“显著差异”的结果：
$$
p(at\ least\ one\ significant\ result) = 1 - p(no\ significant\ results) = 1 - (1 - 0.05)^{20} \approx 0.6415
$$
而在组学数据中，要做数以万计的检验，其中可能出现的假阳性结果的比例不容小觑。

### 多重检验校正

p值本身并没有错，其原本常用的阈值（0.05、0.01）也只是为了在假阳性率和假阴性率之间做平衡。只是在多重检验中，传统阈值变得过于松弛，于是研究者们提出了各种各样新的阈值方法，如校正p值（adjusted p-value）、q值（q-value）、错误发现率FDR（false discovery rate）等，计算方法虽不同，但其目的是一致的：让实验结果更为可信，这一过程即Multiple test correction（多重检验校正）。

FDR最早于1995年由Benjamini和Hochberg提出，其定义是“被错误拒绝的零假设数除以所有被拒绝的零假设数”的期望。他们的方法也很简单，针对给定的原阈值α，将p1,...,pn按从小到大排序后，找到最大的正整数k，使得其满足下式即可。
$$
p_k \leq \frac{k}{n} \alpha
$$
DESeq2和edgeR使用的都是Benjamini-Hochberg方法。

***

> _请结合上课时所讲的知识阐述DESeq2和edgeR中如何对数据进行 normalization，列出并解释具体的公式 。_

### DESeq2:

1.  **Size Factor Normalization (DESeq):**
    
    -   DESeq2使用size factor进行归一化。每个样本都有一个size factor，它是通过总数归一化计算得到的，表示每个样本的总读数与一个参考样本的总读数之比。
    -   公式：
$$
Size\ Factor_i=\frac{Total\ Counts\ in\ Sample_i}{Geometric\ Mean\ of\ Total\ Counts\ Across\ All\ Samples}
$$
    -   样本$i$的size factor表示为该样本的总读数与所有样本的总读数的几何平均的比值。
2.  **Regularized Log Transformation:**
    
    -   归一化后，DESeq2对数据进行对数转换，以稳定方差和使数据更符合正态分布。
    -   公式：
$$
Normalized\ Counts_{ij}=log⁡_2(\frac{Raw\ Counts_{ij}}{Size Factor_{ij}})
$$
### edgeR:

1.  **TMM (Trimmed Mean of M-values) Normalization:**
    
    -   edgeR使用TMM方法进行归一化。TMM首先计算M值（比例差异的对数）的均值，然后通过去掉一些异常值进行修正。
    -   公式：
$$
TMM\ Scaling\ Factor_i=\frac{Trimmed\ Mean\ of\ M_{values}\ Across\ Libraries}{Trimmed\ Mean\ of\ M_{values}\ for\ Library}
$$
    -   归一化后，每个样本都被乘以其相应的TMM Scaling Factor。
2.  **Common and Tagwise Dispersion Estimation:**
    
    -   edgeR使用归一化后的数据进行离散度估计，以更准确地捕捉基因间和样本间的差异。
    -   公式：
 $$
 Normalized\ Counts_{ij}=\frac{Raw\ Counts_{ij}}{TMM\ Scaling\ Factor_{i}}
$$

***

> _利用我们以上介绍的方法和数据，分别使用 DESeq2和 edgeR找出uvr8突变型（uvr8）在光照前后的差异基因，保存为文本文件_

### DESeq2:

```
# 加载 DESeq2 包 
library(DESeq2)
# 读取数据
raw.counts <- read.table("documents-export-2023-12-02/count_exon.txt", sep='\t', header = T,row.names = 1)
# 只使用uvr8突变型数据进行分析
uvr8.raw.counts <- raw.counts[,c("UD1_1", "UD1_2", "UD1_3", "UD0_1", "UD0_2", "UD0_3")]
# 过滤掉表达量过低的基因
uvr8.filtered.counts <- uvr8.raw.counts[rowMeans(uvr8.raw.counts) > 5, ]
# 设置control和treatment
conditions <- factor(c(rep("Control", 3), rep("Treatment", 3)),levels = c("Control","Treatment"))
colData <- data.frame(row.names = colnames(uvr8.filtered.counts),conditions=conditions)
# 创建 DESeqDataSet 对象
dds <- DESeqDataSetFromMatrix(uvr8.filtered.counts, colData, design = ~conditions)
# 进行差异分析
dds <- DESeq(dds)
# 获取结果
res <- results(dds)
# 筛选出有差异的基因
# 过滤标准: padj < 0.05, log2 fold change > 1
diff.table <- subset(res, padj < 0.05 & abs(log2FoldChange) > 1)
# 将结果保存至"uvr8.light.vs.dark.txt
write.table(diff.table,"wt.light.vs.dark.txt", sep='\t', row.names = T, quote = F)
```
### edgeR:

```
# 加载 edgeR 包 
library(edgeR)
# 读取数据
raw.counts <- read.table("documents-export-2023-12-02/count_exon.txt", sep='\t', header = T,row.names = 1)
# 只使用uvr8突变型数据进行分析
uvr8.raw.counts <- raw.counts[,c("UD1_1", "UD1_2", "UD1_3", "UD0_1", "UD0_2", "UD0_3")]
# 过滤掉表达量过低的基因
uvr8.filtered.counts <- uvr8.raw.counts[rowMeans(uvr8.raw.counts) > 5, ]
# 设置control和treatment
conditions <- factor(c(rep("Control", 3), rep("Treatment", 3)),levels = c("Control","Treatment"))
#获取design矩阵
design <- model.matrix(~conditions)
# 定义edgeR用于存储基因表达信息的DGEList对象
y <- DGEList(counts = uvr8.filtered.counts) 
# TMM标准化 (TMM 实际上是edgeR的默认参数)
y <- calcNormFactors(y, method="TMM")
# 估计dispersion
y <- estimateDisp(y,design = design)
# 拟合广义线性模型
fit <- glmFit(y, design = design)
# 似然比检验
# coef = 2指的是对design矩阵的第二列（即是否照光）对应的系数进行检验
lrt <- glmLRT(fit,coef=2) 
# 它返回所有基因的结果
diff.table <- topTags(lrt, n = nrow(y))$table
# 筛选出有差异的基因
# 过滤标准: FDR < 0.05, |log2FC|>1
diff.table.filtered <- diff.table[abs(diff.table$logFC) > 1 & diff.table$FDR < 0.05,]
# 保存差异分析结果
write.table(diff.table.filtered, file = 'uvr8.light.vs.dark_edgeR.txt', sep = "\t", quote = F, row.names = T, col.names = T)
```

***

> _对于uvr8突变型的差异基因，定义|log2FC|>1，FDR<0.05的基因为差异表达基因。比较两个软件得到的差异基因有多少是重合的，有多少是不同的，用venn图的形式展示_
```
# 加载所需的包
library(VennDiagram)
# 读取 edgeR 文件，跳过第一行，直接提取第一列
edgeR_file <- "uvr8.light.vs.dark_edgeR.txt"
edgeR_genes <- read.table(edgeR_file, header = TRUE, colClasses = "character", sep = "\t", skip = 1)[, 1]
# 读取 DESeq2 文件，直接提取第一列
DESeq2_file <- "uvr8.light.vs.dark_DESeq2.txt"
DESeq2_genes <- read.table(DESeq2_file, header = TRUE, colClasses = "character", sep = "\t", skip = 1)[, 1]
#  创建包含 EdgeR 和 DESeq2 基因列表的命名列表
gene_lists <- list(EdgeR = edgeR_genes, DESeq2 = DESeq2_genes)
# 设置颜色
venn_colors <- c("skyblue", "salmon")
# 使用 venn.diagram 绘制 Venn 图
venn_result <- venn.diagram(
  x = gene_lists,
  category.names = c("EdgeR", "DESeq2"),
  filename = "DEseq2&edgeR差异基因.png",
  output.width = 800,
  output.height = 800,
  output.res = 300,
  resolution = 300,
  cat.cex = 1.5,
  cex = 2,
  fontfamily = "sans",
  fontface = "bold",
  lwd = 2,
  col = venn_colors,
  fill = venn_colors,
  alpha = 0.5
)
```

***

> _对于edgeR找出的FDR<0.05的基因，选出log2FoldChange最大的10个基因和最小的10个基因，计算表达量log10CPM的Z-score并作热图（heatmap）_
```
# 读取edgeR找出的差异基因文件
file_path <- "uvr8.light.vs.dark_edgeR.txt"
data <- read.table(file_path, header = TRUE, sep = "\t")
# 找到logFC最大的10行和最小的10行
top_10_max <- data[order(data$logFC, decreasing = TRUE), ][1:10, ]
top_10_min <- data[order(data$logFC, decreasing = FALSE), ][1:10, ]
# 合并最大和最小的数据
selected_data <- rbind(top_10_max, top_10_min)
# 读取原始的uvr8突变型数据
raw.counts <- read.table("documents-export-2023-12-02/count_exon.txt", sep='\t', header = T,row.names = 1)
uvr8.raw.counts <- raw.counts[,c("UD1_1", "UD1_2", "UD1_3", "UD0_1", "UD0_2", "UD0_3")]
# 计算CPM.matrix
CPM.matrix <- t(1000000 * t(uvr8.raw.counts) / colSums(uvr8.raw.counts))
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
# 保留selected_data中的20个基因
uvr8_top_z.scores <- z.scores[rownames(z.scores) %in% rownames(selected_data), ]
# 使用pheatmap绘制热图
library(pheatmap)
pheatmap(uvr8_top_z.scores, 
         color = colorRampPalette(c("blue", "white", "red"))(100),
         main = "Z-Scores Heatmap", show_rownames = TRUE)
```


> _从[wt.light.vs.dark.all.txt](https://cloud.tsinghua.edu.cn/d/ad22768345664924b202/?p=%2FFiles%2FPART_II%2F3.1.go_kegg&mode=list)(这是我们在[差异表达](https://book.ncrnalab.org/teaching/part-iii.-ngs-data-analyses/2.rna-seq/2.3.differential_expression_with_deseq2-edger)一节获得的野生型的结果)中选取显著上调的(FDR<0.05, logFC>1)的基因进行GO分析。_

写一个R脚本选取显著上调的(FDR<0.05, logFC>1)的基因
```
# 读取数据
data <- read.table("wt.light.vs.dark.all.txt", header = TRUE, sep = "\t")
# 检查缺失值
missing_values <- sum(is.na(data$padj) | is.na(data$log2FoldChange))
# 如果存在缺失值，选择忽略它们
if (missing_values > 0) {
  filtered_data <- data[complete.cases(data) & data$padj < 0.05 & data$log2FoldChange > 1, ]
} else {
  # 否则，直接进行条件筛选
  filtered_data <- data[data$padj < 0.05 & data$log2FoldChange > 1, ]
}
# 导出符合条件的基因名
row_names <- rownames(filtered_data)
write.table(row_names, file = "filtered_data_row_names.txt", col.names = FALSE, quote = FALSE, row.names = FALSE)
```
将filtered_data_row_names.txt文件中的基因名输入http://geneontology.org/进行Go分析，操作过程见Go_1.png和 Go_2.png文件，分析结果见Go_results.txt文件

***

> _请问上面的例子中， Fold Enrichment和P value是如何计算的? 请写出公式，并解释原理。此外，在定义显著富集的 GO terms 时为什么一般不是参考P value的大小，而是要计算一个 FDR来做为参考？_


Fold Enrichment计算公式：
$$
Fold\ Enrichment=\frac{k}{K\cdot n/N}
$$
-   N: numbers of one organism's genes annotated with GO or of the user-provided background . 
-   n: numbers of genes mapped to the background in the query list
-   K: numbers of genes in one GO term
-   k: the counts of genes mapped to the GO term in the query list

Fold Enrichment是指在一组基因中，与预期相比，某个GO term 中的基因数量的倍增程度。
上述公式中，k是实际观察到的基因数，K*n/N是预期的基因数（即该Go term中所有的基因数乘上输入基因数量占全部基因数量的比例n/N），Fold Enrichment值大于1表示在该GO term中的基因数比预期的要多，而Fold Enrichment值小于1表示基因数比预期的要少。

raw P value计算公式：
$$
P=\frac{\begin{pmatrix}  
  n \\  
  k 
\end{pmatrix}
\begin{pmatrix}  
  N-n \\  
  K-k 
\end{pmatrix}}{\begin{pmatrix}  
  N \\  
  K 
\end{pmatrix}}
$$
尽管P值可以告诉我们一个观察到的Fold Enrichment是否显著，但在进行多重比较时，可能会出现误差。为了控制多重比较的错误，引入了False Discovery Rate（FDR）。具体解释可以见第一个问题。

> _请用 KEGG enrichment 分析上一章(GO enrichment analysis)中的基因集，比较两章的结果，总结两种方法得到的生物学意义有哪些异同。_
> 
将filtered_data_row_names.txt文件中的基因名输入[DAVID Functional Annotation Tools (ncifcrf.gov)](https://david.ncifcrf.gov/tools.jsp)进行KEGG富集分析，操作过程见KEGG_1.png文件，分析结果见KEGG_2和KEGG_3文件

### GO分析：

1.  **注重功能：** GO分析主要关注基因的功能。它将基因分为三个大类：分子功能（Molecular Function）、生物过程（Biological Process）、细胞组分（Cellular Component）。每个大类都包含多个子类，形成一个层次结构。
    
2.  **信息层次：** GO分析提供了一个层次化的信息结构，可以看到一个生物学过程如何与更一般或更具体的过程相关联。
    
3.  **广泛应用：** GO分析通常用于宏观的生物学问题，例如了解一个基因集合在生物学上的共同功能。
    

### KEGG分析：

1.  **注重通路：** KEGG分析主要关注基因参与的生物通路。生物通路是一系列相互作用的分子和反应，形成一个生物学功能单元。
    
2.  **信息全面：** KEGG提供了对基因参与的通路的详细信息，包括基因之间的相互作用、代谢网络、信号通路等。
    
3.  **应用于代谢和信号：** KEGG分析通常用于更具体的问题，例如了解一个基因集合在代谢或信号通路中的调控。



