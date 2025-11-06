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
File->setting->Tools->External Tools->
Name: 工具名称随便一个
Program: 引入“designer.exe”路径 
```
![](/file/QTDesigner.png)
```bash
# 配置PyUic
Name: 工具名称随便一个
program: pyuic6.exe 的路径
Argument: -o $FileNameWithoutExtension$.py $FileName$
Working directory: $FileDir$
```
![PyUic](/file/PyUic.png)

# 转移conda环境 虚拟环境
```bash
#pc1安装conda-pack
pip install conda-pack
# 打包自己的conda环境虚拟环境
conda pack -n py38  #wxs为环境名，打包之后的文件名为wxs.tar.gz

# 到新的anaconda3 
# anaconda3的环境文件夹名为“C:\\Users/wangk/.conda/envs/”
# 进入文件夹解压
# 最后激活
conda activate py38

```