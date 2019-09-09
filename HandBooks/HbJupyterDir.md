# Jupyter notebook自动生成目录的插件

感谢沥川同学的分享, hysic同学的解决方案. 将其粘贴到这里来供大家使用. 

* 插件是[jupyter_contrib_nbextensions](https://github.com/ipython-contrib/jupyter_contrib_nbextensions)
* 效果如下
<img width="1394" alt="jupyter-notebook-img" src="https://user-images.githubusercontent.com/24667603/31525167-ee1d2eea-af83-11e7-9536-59b689deecbe.png">

## 为Jupyter notebook自动添加目录
![image](https://user-images.githubusercontent.com/24667603/31534475-b188c88e-afbc-11e7-9662-95d757c79c24.png)
### 第一步：用pip安装插件jupyter_contrib_nbextensions
`pip install jupyter_contrib_nbextensions`
### 第二步：安装javascript 和 css 文件
`jupyter contrib nbextension install --user`
### 第三部：勾选Nbextensions插件
![image](https://user-images.githubusercontent.com/24667603/31534590-34f6c388-afbd-11e7-94ef-bde2f205f4ea.png)
### 第四步：勾选Table of Contents选项
![wechatimg113](https://user-images.githubusercontent.com/24667603/31534683-928a1cd4-afbd-11e7-9074-05ced9b66917.jpeg)

 点选这个按钮：
![image](https://user-images.githubusercontent.com/24667603/31713467-f88f8df2-b3c3-11e7-9500-6b5f3718babf.png)

打开现有的notebook，并没有出现显示目录的那个显示目录的按钮（右上角的那个），新建notebook也不行。

如果`notebook < 5.2.0`的话无法创建工具栏按钮。在命令行输入`jupyter notebook --version`，果然低于5.2.0。他的[建议](https://github.com/ipython-contrib/jupyter_contrib_nbextensions/issues/1127#issuecomment-337681138)是"reinstall from the repo master"，我试了一下，也没有成功，原因不明。但我想既然是`notebook`版本太低，那我就升级`notebook`好了，命令行运行`pip install --upgrade notebook`，重新启动jupyter之后，显示目录的按钮终于出现了。

## 关联
[欢迎在此分享你遇到的 ch0 优秀资源／实践 · Issue #8](https://github.com/AIHackers/DeepLearning101-002/issues/8)

## changelog
- 20171121 lgh init 20 min