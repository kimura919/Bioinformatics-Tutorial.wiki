> _什么是Multiple test correction? 并解释 q value(很多时候也叫FDR) 和 p value 的差别。_

Multiple test correction（多重检验校正）是在进行多个假设检验时控制错误发现率（False Discovery Rate，FDR）的过程。当你进行多个统计检验时，由于进行多次检验会增加发生假阳性（Type I 错误）的可能性，因此需要采取措施来调整结果，以保证整体的错误发现率在合理范围内。

常见的多重检验校正方法包括Bonferroni校正、Benjamini-Hochberg校正等。这些方法的目标是调整每个检验的p值（原假设的拒绝程度），以确保在进行多次检验时，整体的FDR得到控制。

接下来解释一下q值和p值的差别：

p值（p-value）： 在统计学中，p值是在原假设成立的情况下，观察到的统计量或更极端情况出现的概率。p值越小，表示在原假设成立的情况下获得观察到的统计量的概率越小，因此我们可能拒绝原假设。

q值（q-value）： q值是False Discovery Rate（FDR，错误发现率）调整后的p值。FDR是在所有拒绝原假设的检验中，实际上是错误的比例。q值是一种控制FDR的方法，它表示在进行多重检验时，以某个p值为阈值时，期望的FDR水平。换句话说，q值告诉你，在这个阈值下，你能容忍多少被错误发现的假阳性。

在实践中，当研究者进行大量的统计检验时，使用q值和FDR控制是比较常见的，因为它提供了一种权衡发现显著性和控制错误率的方法。

> _请结合上课时所讲的知识阐述DESeq2和edgeR中如何对数据进行 normalization，列出并解释具体的公式 。_

> _利用我们以上介绍的方法和数据，分别使用DESeq2和edgeR找出uvr8突变型（uvr8）在光照前后的差异基因，保存为文本文件_

> _对于uvr8突变型的差异基因，定义|log2FC|>1，FDR<0.05的基因为差异表达基因。比较两个软件得到的差异基因有多少是重合的，有多少是不同的，用venn图的形式展示_

> _对于edgeR找出的FDR<0.05的基因，选出log2FoldChange最大的10个基因和最小的10个基因，计算表达量log10CPM的Z-score并作热图（heatmap）_

> _从[wt.light.vs.dark.all.txt](https://cloud.tsinghua.edu.cn/d/ad22768345664924b202/?p=%2FFiles%2FPART_II%2F3.1.go_kegg&mode=list)(这是我们在[差异表达](https://book.ncrnalab.org/teaching/part-iii.-ngs-data-analyses/2.rna-seq/2.3.differential_expression_with_deseq2-edger)一节获得的野生型的结果)中选取显著上调的(FDR<0.05, logFC>1)的基因进行GO分析。_

> _请问上面的例子中， Fold Enrichment和P value是如何计算的? 请写出公式，并解释原理。此外，在定义显著富集的 GO terms 时为什么一般不是参考P value的大小，而是要计算一个 FDR来做为参考？_

> _请用 KEGG enrichment 分析上一章(GO enrichment analysis)中的基因集，比较两章的结果，总结两种方法得到的生物学意义有哪些异同。_