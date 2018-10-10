# 1.flask介绍
Flask是一个基于Python实现的web开发的'微'框架
Flask和Django一样，也是一个基于MVC设计模式的Web框架
### [flask中文文档](http://docs.jinkan.org/docs/flask/)
flask流行的主要原因：
>* 有非常齐全的官方文档，上手非常方便
>* 有非常好的拓展机制和第三方的拓展环境，工作中常见的软件都有对应的拓展，自己动手实现拓展也很容易
>* 微型框架的形式给了开发者更大的选择空间
#2.安装flask
##2.1 虚拟环境搭建
> virtualenv --no-sitr-packages flaskenv
> 激活windows下的虚拟环境
> cd Scriptss
> activate
##2.2 安装
> pip install flask
# 3 基于flask的最小应用
创建hello.py文件
```
from flask import Flask

app = Flask(__name__)

@app.route('/')
def gello_world():
	return 'Hello World'

if __name__ == '__main__':

	app.run()
运行：python hello.py
```