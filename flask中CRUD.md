# 1.数据库增删改查
定义模型，并定义初始化的函数
```
class Student(db.Model):

    s_id = db.Column(db.Integer, primary_key=True, autoincrement=True)
    s_name = db.Column(db.String(16), unique=True)
    s_age = db.Column(db.Integer, default=1)

    __tablename__ = "student"

    def __init__(self, name, age):
        self.s_name = name
        self.s_age = age
```
## 1.1 増-批量增加
第一种方式
```
@blue.route('/createstus/')
def create_users():
    stus = []
    for i in range(5):
		# 实例化Student的对象
        s = Student()
		# 对象的属性赋值
        s.s_name = '张三%s' % random.randrange(10000)
        s.s_age = '%d' % random.randrange(100)
        stus.append(s)
	# 添加需要创建的数据
    db.session.add_all(stus)
	# 提交事务到数据库
    db.session.commit()

    return '创建成功'
```
注：在创建单条数据的时候使用db.session.add()，在创建多条数据的时候使用db.session.add_all()
第二种方式：
```
@blue.route('/createstus/')
def create_users():
    stus = []
    for i in range(5):
		# 使用类的初始化去创建Student对象
        s = Student('张三%s' % random.randrange(10000),
                    '%d' % random.randrange(100))
        stus.append(s)

    db.session.add_all(stus)
    db.session.commit()

    return '创建成功'
```
## 1.2 查—使用运算符
获取查询集
```
filter(类名.属性名.运算符(‘xxx’))
filter(类名.属性 数学运算符 值)
```
运算符
```
contains： 包含
startswith：以什么开始
endswith：以什么结束
in_：在范围内
like：模糊
__gt__: 大于
__ge__：大于等于
__lt__：小于
__le__：小于等于
```
筛选
```
offset()

limit()

order_by()

get()

first()

paginate()
```
逻辑运算：
```
与
	and_
	filter(and_(条件),条件…)

或
	or_
	filter(or_(条件),条件…)

非
	not_
	filter(not_(条件),条件…)
```
for example
1.查询学生的id为3，4，5，6，16的的学生信息，使用**in_逻辑运算**
```
 @blue.route('/getstubyids/')
 def get_stu_by_ids():

 	students = Student.query.filter(Student.s_id.in_([3,4,5,6,16]))
 	return render_template('StudentList.html', students=students)
```
2.查询学生的年龄小于18岁的学生的信息
```
Student.query.filter(Student.s_age < 18)
```
3.查询学生的姓名以什么开始或者以什么结尾的学生的信息**startswith和endswith**
```
 students = Student.query.filter(Student.s_name.startswith('张'))
 students = Student.query.filter(Student.s_name.endswith('2'))
```