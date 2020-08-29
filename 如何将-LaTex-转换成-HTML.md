以下为在 CentOS 上将 LaTex 转换成 HTML 的步骤

步骤1：安装 texlive

```bash
wget http://mirror.ctan.org/systems/texlive/tlnet/install-tl-unx.tar.gz`
tar -zxvf install-tl-unx.tar.gz
cd install-tl-20200522
./install-tl
```

步骤2：安装 ghostscript

`yum install ghostscript`

步骤3：设置环境变量

```
PATH=/usr/local/texlive/2020/bin/x86_64-linux:$PATH; export PATH
MANPATH=/usr/local/texlive/2020/texmf-dist/doc/man:$MANPATH; export MANPATH
INFOPATH=/usr/local/texlive/2020/texmf-dist/doc/info:$INFOPATH; export INFOPATH
```

步骤4：执行转换命令

假设 LaTex 文件为 main.tex，则执行以下命令可以在当前目录下创建一个名为 html 的目录，其中包括相应的输出文件 html, css, img 等等
```
make4ht main.tex -d html
```