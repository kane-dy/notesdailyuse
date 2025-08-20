#  1、pip 设置
## 1.1、查看当前 pip 配置
```bash
#首先，可以使用以下命令查看当前 pip 的配置信息：
pip config list
```

## 1.2、设为默认
```bash
### 升级 pip 到最新的版本后进行配置：
python -m pip install --upgrade pip
### 清华源
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
```

## 1.3、查看配置
```bash
# 查看配置是否正确
pip config list
```