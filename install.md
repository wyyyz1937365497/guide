# 西南一楼数字孪生计划

## 这份 readme 是为了想要参与开发本项目的同学而写的开发说明与教程，请一定要细心阅读

## Git 与 python 环境部署教程（请不会使用这两个工具的同学一步一步的按照教程来，不要无脑在群里问，有时优先 bing 上搜）

### GIT（代码同步工具）

请在科学上网环境下进行下列操作
git 下载链接[Git - Install for Windows](https://git-scm.com/install/windows)

![1763994123551](images/README/1763994123551.png)

点击下载

![1763994272712](images/README/1763994272712.png)

双击运行

![1763994304982](images/README/1763994304982.png)

接下来无脑一路Next和OK，路径可以自选

### Python

我们使用miniconda管理环境
[Free Download | Anaconda](https://www.anaconda.com/download)
这个页面滑倒最下面
![1763994942805](images/README/1763994942805.png)
![1763995051728](images/README/1763995051728.png)
![1763995115480](images/README/1763995115480.png)
建议调成这样方便在vscode中使用
接下来无脑一路Next和OK
安装完成后打开你的终端
![1763996283139](images/install/1763996283139.png)
输入

```
conda init --all
```

![1763996849734](images/install/1763996849734.png)
输出如图，然后关闭终端重新打开并关闭代理
输入

```
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/msys2
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/main/
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/free/
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud/conda-forge/
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud/msys2/
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud/bioconda/
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud/menpo/
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud/pytorch/

pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
```

### Vscode

[Download Visual Studio Code - Mac, Linux, Windows](https://code.visualstudio.com/Download)
这个安装应该不用教
![1763995361273](images/README/1763995361273.png)
搜Chines
![1763995416221](images/README/1763995416221.png)
搜python
![1763995478622](images/README/1763995478622.png)
装这几个

