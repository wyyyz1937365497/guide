# 西南一楼数字孪生计划

## 这份 readme 是为了想要参与开发本项目的同学而写的开发说明与教程，请一定要细心阅读

[基础环境安装](install.md)

## 项目部署

请保证TUN模式或虚拟网卡模式开启

在vscode中打开一个空文件夹，
![1763995754262](images/README/1763995754262.png)
在终端中输入

```
git config --global user.name "你的github用户名"
git config --global user.email "你的github邮箱地址"
```

可能会跳出一个要求你进行github身份验证的窗口，正常填，然后确认

```
git clone https://github.com/Southwest-Building-1-Digital-Twin/DROM.git
cd DROM
```

出现以下内容即为clone完成
![1763996141051](images/README/1763996141051.png)
在终端中输入

```
conda create -n Drom python=3.12 -y
```

出现
![1763997422204](images/README/1763997422204.png)
即为创建完成，输入激活环境

```
conda activate Drom
```

然后输入安装pip包

```
pip install -r requirements.txt
```

## 启动项目与调试

在vscode中打开`app.py`
![1763997876319](images/README/1763997876319.png)
![1763997952179](images/README/1763997952179.png)
![1763997985847](images/README/1763997985847.png)
按住crtl左键点击`http://127.0.0.1:5000`即可打开网页

