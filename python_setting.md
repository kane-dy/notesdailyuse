# anconda
```bash
#官网下载
https://www.anaconda.com/download/success
#清华镜像
https://mirrors.tuna.tsinghua.edu.cn/anaconda/archive/
#下载成功后安装
# 安装成功后配置ancond环境
C:\ProgramData\anaconda3
C:\ProgramData\anaconda3\Scripts
C:\ProgramData\anaconda3\Scripts\Library\bin
# 测试环境
conda --version
```
# anconda 常用命令

```bash
# 查看环境
conda env list

#创建环境
conda create -n py38 python=3.8

#切换环境
conda activate py38
```
#  pip 设置

```bash
#首先，可以使用以下命令查看当前 pip 的配置信息：
pip config list

# 升级 pip 到最新的版本后进行配置：
python -m pip install --upgrade pip

# 清华源
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple

# 查看配置是否正确
pip config list
```

# pip命令
```bash
# pip 官网
https://pypi.org/

# 安装yolo
pip install ultralytics==8.3.168

# 安装 pywin
pip install pywin32==311

# 列出所有安装的包
pip list

```

# PyCharm
```bash
# 配置QTDesigner
![Image text](https://codeup.aliyun.com/5ea8fd56e17c0e0001fda3f3/wk1817/notesdailyuse/blob/06aee8773291ed8fad8336d2d9f340aabfc1654b/QTDesigner.png)

File->setting->Tools->External Tools->
Name: 工具名称随便起一个
Program: 引入“designer.exe”路径 
点击OK

# 配置PyUic
[PyUic](PyUic.png)
program: pyuic6.exe 的路径
Argument: -o $FileNameWithoutExtension$.py $FileName$
Working directory: $FileDir$
```