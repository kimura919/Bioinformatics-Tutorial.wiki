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
>_ 3) 通过软件计算，判断给出文件shape02数据是来自哪一种sequencing protocols （strand nonspecific, strand specific - forward, strand specific - reverse)，并选择合适的参数计算shape02的read count matrix，给出AT1G09530基因(PIF3基因)上的counts数目。_
```
docker load -i D:\Docker\bioinfo_expmat-3.0.tar.gz
docker run --name=expmat_linux -dt -h expmat_docker --restart unless-stopped -v D:\Docker\expmat_share:/home/test/share bioinfo/expmat:3.0 /bin/bash
docker exec -it expmat_linux /bin/bash