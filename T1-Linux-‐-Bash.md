# 操作 
```
docker exec -it yuxinyu_linux bash
mkdir bashprac
mv /home/test/share/bash_homework /home/test/bashprac/
cd bashprac
touch bash.sh
chmod u+x bash.sh
vim bash.sh
```
# bash 脚本
```
#!/bin/bash

> filenames.txt
> dirname.txt

if [ -d "bash_homework" ]; then
  find bash_homework -type f -exec basename {} \; >> filenames.txt
  find bash_homework -type d -exec basename {} \; >> dirname.txt
else
  echo "bash_homework 文件夹不存在。"
fi
```
# filename.txt 
```
test3.sh
chrom.size
b.filter_random.pl
insitiue.txt
b1.txt
wigToBigWig
number.sh
test.sh
c.txt
dir.txt
image
a1.txt
f1.txt
e1.txt
out.bw
test.txt
bam_wig.sh
if.sh
d1.txt
a.txt
c1.txt
test4.sh
read.sh
.DS_Store
random.sh
mouse_geneExp.txt
human_geneExp.txt
name.txt
._perl5
._genome
._db
._datatable
._insitiue.txt
._software
._a-docker
._b.filter_random.pl
._mouse_geneExp.txt
._human_geneExp.txt
._ibme
._test
._read.sh
._number.sh
._tcga
._out.bw
._test.txt
._image
._a1.txt
._tmp_script
._module
._backup
._dir.txt
._chrom.size
._tmp
._node_modules
._mogproject
._RBP_map
._app
._b1.txt
._script_backup
._wigToBigWig
._postar_app
._bam_wig.sh
._d1.txt
._home
._test4.sh
._a.txt
._c1-RBPanno
._c1.txt
._c.txt
._x-rbp
._map2
._f1.txt
._exRNA
._postar2
._script
._test3.sh
._highcharts
._postar.docker
._l-lwl
._var
._test.sh
._rout
._hub29
._e-annotation
._.DS_Store
._e1.txt
._download
._random.sh
._mljs
._git
._name.txt
._biosoft
._if.sh
._bin
._bash_homework
```
# dirname.txt
```
bash_homework
bash_homework
node_modules
mljs
home
script
c1-RBPanno
l-lwl
e-annotation
git
module
backup
postar2
highcharts
hub29
postar.docker
RBP_map
genome
perl5
download
rout
db
a-docker
exRNA
datatable
ibme
app
script_backup
mogproject
test
tmp_script
tcga
biosoft
bin
map2
postar_app
tmp
x-rbp
var
software
__MACOSX
bash_homework
```