> _什么是Multiple test correction? 并解释 q value(很多时候也叫FDR) 和 p value 的差别。_

### 检验，多重检验

参考资料：[统计笔记_余光创](https://guangchuangyu.github.io/statistics_notes/section-8.html);  [多重检验校正_沈文龙博客](https://wenlongshen.github.io/2017/03/12/Multiple-Testing-Correction/);  [Benjamini-Hochberg方法如何控制FDR](https://zhuanlan.zhihu.com/p/342425585)

组学研究，实际把生命科学带入了大数据时代，对统计学的要求越来越高。面对一个又一个的样本，一个接一个的实验，万一科学假设太离谱，或者手抖做的糙，怎么能知道数据结果是不是碰巧成功的？为此，p值频频出现在各种组学数据分析中，RNA-seq、ChIP、GWAS等等等等，研究者最关注的都是p<0.05。
**看似美好的背后，却最容易忽略一个事实：p值是针对单次实验做假设检验，而组学数据往往是同时进行多次检验。**
比如RNA-seq寻找差异表达的基因，实际上进行的假设检验是：基因A是否有差异？基因B是否有差异？基因C是否有差异？

如果取0.05作为p的阈值，大概每20次实验就能得到一个具有显著性差异的结果，换句话讲，即便所有的实验结果实际上都是非显著的，但你依然有64.15%的可能性“观测”到至少一个“显著差异”的结果：

_p(at least one significant result)=1−p(no significant results)=1−(1−0.05)^20≈0.6415_

而在组学数据中，要做数以万计的检验，其中可能出现的假阳性结果的比例不容小觑。

### 多重检验校正

p值本身并没有错，其原本常用的阈值（0.05、0.01）也只是为了在假阳性率和假阴性率之间做平衡。只是在多重检验中，传统阈值变得过于松弛，于是研究者们提出了各种各样新的阈值方法，如校正p值（adjusted p-value）、q值（q-value）、错误发现率FDR（false discovery rate）等，计算方法虽不同，但其目的是一致的：让实验结果更为可信，这一过程即Multiple test correction（多重检验校正）。

FDR最早于1995年由Benjamini和Hochberg提出，其定义是“被错误拒绝的零假设数除以所有被拒绝的零假设数”的期望。他们的方法也很简单，针对给定的原阈值α，将p1,...,pn按从小到大排序后，找到最大的正整数k，使得pk≤knα即可。

\[ p_k \leq \frac{k}{n} \alpha \]



DESeq2和edgeR使用的都是Benjamini-Hochberg方法，该方法计算一个调整后的p值（padj），这个值可以用来判断哪些差异在多重检验中是显著的。一般而言，padj小于某一预定的阈值（比如0.05）被认为是显著的，这意味着在多重检验校正后，该差异依然被认为是统计学上显著的。

以下是其基本思想和步骤：

* 原假设（null hypothesis）： 对于每个单独的假设检验，我们都有一个原假设，通常是关于两个群体之间没有差异。

* 原始p值： 对于每个假设检验，计算一个原始的p值，表示在没有多重检验校正的情况下，观察到的差异是否显著。

* 排序： 将所有的原始p值按照大小进行排序。

* 调整p值： 根据排序后的p值，计算每个p值对应的调整后的p值，即padj。Benjamini-Hochberg方法通过控制期望的错误发现率（通常是FDR，False Discovery Rate），计算调整后的p值。

* 判断显著性： 根据调整后的p值，确定哪些差异是在多重检验中显著的。通常，小于某个预定的阈值（比如0.05）的padj值被认为是显著的。


> _请结合上课时所讲的知识阐述DESeq2和edgeR中如何对数据进行 normalization，列出并解释具体的公式 。_

> _利用我们以上介绍的方法和数据，分别使用DESeq2和edgeR找出uvr8突变型（uvr8）在光照前后的差异基因，保存为文本文件_

> _对于uvr8突变型的差异基因，定义|log2FC|>1，FDR<0.05的基因为差异表达基因。比较两个软件得到的差异基因有多少是重合的，有多少是不同的，用venn图的形式展示_

> _对于edgeR找出的FDR<0.05的基因，选出log2FoldChange最大的10个基因和最小的10个基因，计算表达量log10CPM的Z-score并作热图（heatmap）_

> _从[wt.light.vs.dark.all.txt](https://cloud.tsinghua.edu.cn/d/ad22768345664924b202/?p=%2FFiles%2FPART_II%2F3.1.go_kegg&mode=list)(这是我们在[差异表达](https://book.ncrnalab.org/teaching/part-iii.-ngs-data-analyses/2.rna-seq/2.3.differential_expression_with_deseq2-edger)一节获得的野生型的结果)中选取显著上调的(FDR<0.05, logFC>1)的基因进行GO分析。_

> _请问上面的例子中， Fold Enrichment和P value是如何计算的? 请写出公式，并解释原理。此外，在定义显著富集的 GO terms 时为什么一般不是参考P value的大小，而是要计算一个 FDR来做为参考？_

> _请用 KEGG enrichment 分析上一章(GO enrichment analysis)中的基因集，比较两章的结果，总结两种方法得到的生物学意义有哪些异同。_