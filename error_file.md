# 解决Intellij IDEA 编译运行时出现Error running xxxApplication Command line is too long

Error running 'YudaoServerApplication':Command line is too long. 
Shorten command line for YudaoServerApplication or also for Spring Boot default configuration.

找到.idea文件夹,其中workspace.xml文件中的

```xml
<component name="PropertiesComponent">
```
添加
```xml
"dynamic.classpath":"true"
```
![](/file/running_toolong.png)
