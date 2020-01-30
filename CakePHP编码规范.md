#### 了解项目编码规范

**CakePHP 3.x 使用PSR2编码规范。**

* CakePHP 3.x 编码规范

* PSR2 编码规范中文版

#### 代码规范检查

安装CakePHP代码规范检测插件：

```
composer require --dev 'cakephp/cakephp-codesniffer:dev-master'
```

执行以下命令手动检查代码规范：
```
vendor/bin/phpcs -p --extensions=php --standard=vendor/cakephp/cakephp-codesniffer/CakePHP ./src ./tests ./config ./webroot
```
由于命令很长，可将其写入 ~/.zshrc 文件（已安装ohmyzsh）中简化为 cs 命令：

```
echo "alias cs='vendor/bin/phpcs -p --extensions=php --standard=vendor/cakephp/cakephp-codesniffer/CakePHP ./src ./tests ./config ./webroot'" >> ~/.zshrc
```

然后使其生效：

```
source ~/.zshrc
```
之后在项目根目录就可以直接执行 cs 来运行代码规范检测命令。

#### CakePHP编码Tips

**关于变量命名**

由于框架都是基于Model来设计的，所以数据库的表名称已经具有实际意义，可以作为变量命名的基础。

例如：

```
// $usersTable 作为该table的实例
$usersTable = TableRegistry::get('Users'); 

// 数据结果如果是多个变量应该用复数
$users = $usersTable->find()->all();

// 在对单个记录(Entity)命名时用单数这样层次、意思都很明白
foreach ($users as $user) {
    echo $user->name;
}
```

关于单复数命名规再如分页：

```
// 每页记录数
$pageSize = 10;

// 记录统计
$count = $query->find()->count();

// 复数pages表示总页数
$pages = $count / $pageSize;

// 用单数表示当前页
$page = $_GET['page'];
```

用无意义的字母来命名变量使代码可读性很差，除非它仅仅只在循环内部一次性使用：
```
for ($i = 0; $i < $pages; $i++) {
    // ...
}
```