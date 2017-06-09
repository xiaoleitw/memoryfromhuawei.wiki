@HMI-RM:~$ google-chrome –ignore-certificate-errors

pip install librosa --proxy=http://wx481784:Kaust.1234@proxyhk.huawei.com:8080


在~/.pip/目录下增加pip.conf文件
然后编辑其内容
[global]
trusted-host=rnd-mirrors.huawei.com
index-url=http://rnd-mirrors.huawei.com/pypi/simple/

