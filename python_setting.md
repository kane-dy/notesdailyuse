# 1、anconda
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

#  2、pip 设置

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