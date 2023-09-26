# Load a Docker Image
```
docker load -i D:\Docker\bioinfo_PartI-PartII-PartIII1-3.tar.gz
```
# Run a container from an image
```
docker run --name=yuxinyu_linux -dt -h bioinfo_docker --restart unless-stopped -v D:\Docker\yuxinyu_linux_share:/home/test/share xfliu1995/bioinfo_tsinghua:2
```
# 分析test_command.gtf文件
## host的文件共享给 Docker
将本地文件 test_command.gtf 放在 D:\Docker\yuxinyu_linux_share 路径下，后进入docker建立homework3文件夹并把文件转移到该路径
```
docker exec -it yuxinyu_linux bash
mkdir homework3
mv /home/test/share/test_command.gtf /home/test/homework3/test_command.gtf
cd homework3
```
## 统计行数及字符数
使用命令组合分别统计 test_command.gtf 文件的行数以及字符数。
```
wc -l test_command.gtf && wc -c test_command.gtf
```
输出结果：
```
8 test_command.gtf
636 test_command.gtf
```
## 关键词搜索返回行
利用 grep 等命令尝试筛选并输出示例文件中以 chr_ 起始，并且基因id为 YDL248W 的行
```
grep '^chr_' test_command.gtf | grep 'gene_id "YDL248W"'
```
输出结果：
```
chr_IV  ensembl gene    1802    2953    .       +       .       gene_id "YDL248W"; gene_version "1";
chr_IV  ensembl transcript      802     2953    .       +       .       gene_id "YDL248W"; gene_version "1";
chr_IV  ensembl start_codon     1802    1804    .       +       0       gene_id "YDL248W"; gene_version "1";
```
## sed编辑文件
利用 sed 等命令将示例文件中的 chr_ 替换为 chromosome_ 并输出每行的第1，3，4，5列。（无需改动原文件，只输出结果）
```
sed 's/chr_/chromosome_/g' test_command.gtf | awk '{print $1, $3, $4, $5}'
```
输出结果：
```
chromosome_IV gene 1802 2953
chromosome_IV transcript 802 2953
chromosome_IV exon 1802 2953
chromosome_IV CDS 1802 950
chromosome_IV start_codon 1802 1804
chromosome_IV stop_codon 2951 2953
chromosome_IV gene 762 3836
chromosome_IV transcript 3762 836
```
## 互换及排序
通过man命令以及更多的资料学习简单的 awk 命令，尝试互换示例文件的第2列和第3列，并且对输出结果利用 sort 命令依照第4和第5列数字大小排序，将最终结果输出到result.gtf文件中。
```
awk '{temp = $2; $2 = $3; $3 = temp; print}' test_command.gtf | sort -k4,4n -k5,5n > result.gtf
cat result.gtf
```
输出结果：
```
chromosome_IV gene ensembl 762 3836 . + . gene_id "YDL247W-A"; gene_version "1";
chr_IV transcript ensembl 802 2953 . + . gene_id "YDL248W"; gene_version "1";
chromosome_IV CDS ensembl 1802 950 . + 0 gene_id "YDL248W"; gene_version "1";
chr_IV start_codon ensembl 1802 1804 . + 0 gene_id "YDL248W"; gene_version "1";
chr_IV gene ensembl 1802 2953 . + . gene_id "YDL248W"; gene_version "1";
chromosome_IV exon ensembl 1802 2953 . + . gene_id "YDL248W"; gene_version "1";
chromosome_IV stop_codon ensembl 2951 2953 . + 0 gene_id "YDL248W"; gene_version "1";
chr_IV transcript ensembl 3762 836 . + . gene_id "YDL247W-A"; gene_version "1";
```
## 更改文件权限
更改示例文件的权限，使得文件所有者及所在用户组用户可读、写、执行而其他用户只可读，展示权限修改前后的权限变化。
```
ls -l test_command.gtf
chmod 774 test_command.gtf
ls -l test_command.gtf
```
权限修改前
```
-rwxrwxrwx 1 test test 636 Sep 26 14:12 test_command.gtf
```
权限修改后
```
-rwxrwxr-- 1 test test 636 Sep 26 14:12 test_command.gtf
```





