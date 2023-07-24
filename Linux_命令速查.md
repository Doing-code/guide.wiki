# Linux

## 基础命令

### Linux目录结构

Linux的目录结构是一个树型结构，Linux没有盘符概念，只有一个根目录`/`，所以文件都挂载到根目录下，Linux中一切皆文件，一个设备、磁盘、网卡等都是一个文件。

![](https://github.com/Doing-code/guide/blob/main/image/linux_目录结构.png)

Windows路径描述是`\`，而Linux路径描述是`/`。表示层级关系。

### Linux基础命令

#### ls

- 作用：列出目录下的内容。

- 命令：`ls [option] [Linux路径]`
  
  - option，可选项参数：
    
    - `-a`：列出所以内容，包括隐藏文件。
    
    - `-l`：使用较长格式列出信息（文件的详细信息，如权限、创建时间等）。
    
    - -`h`：与`-l`一起使用，以易于阅读的格式输出文件大小，(例如 1K 234M 2G)
    
    - 其他指令：可通过命令`ls --help`进行查看。
  
  - 如果携带了Linux路径，则列出指定路径的内容信息。

```shell
[root@server7 test]# ls
Hello.java  test01

[root@server7 test]# ls -a
.  ..  Hello.java  test01

[root@server7 test]# ls -l
总用量 0
-rw-r--r--. 1 root root 0 7月  24 16:08 Hello.java
drwxr-xr-x. 2 root root 6 7月  24 16:08 test01

[root@server7 test]# ls -l -h
总用量 4.0K
drwxr-xr-x. 3 root root   38 7月  24 16:08 .
dr-xr-x---. 7 root root 4.0K 7月  24 16:08 ..
-rw-r--r--. 1 root root    0 7月  24 16:08 Hello.java
drwxr-xr-x. 2 root root    6 7月  24 16:08 test01

[root@server7 /]# ls -l -h ~/test/
总用量 0
-rw-r--r--. 1 root root 0 7月  24 16:08 Hello.java
drwxr-xr-x. 2 root root 6 7月  24 16:08 test01

[root@server7 /]# ls -l -h ~/test/Hello.java 
-rw-r--r--. 1 root root 0 7月  24 16:08 /root/test/Hello.java
```

### 目录切换相关命令(cd/pwd)

#### cd

cd是 change directory 的缩写。

- 作用：目录切换。

- 命令：`cd [路径]`。
  
  - 如果不携带路径，表示切换到当前用户的home目录。
  
  - 如果携带路径，表示切换到指定目录。

```shell
[root@server7 ~]# cd /
[root@server7 /]# cd ~
[root@server7 ~]#
```

#### pwd

pwd是Print Work Directory的缩写。

- 作用：查看当前所在目录。

- 命令：`pwd`。

```shell
[root@server7 /]# pwd
/
```

### 相对路径&绝对路径&特殊路径符

- 相对路径：以当前目录为起点，描述路径的一种写法。路径描述不需要以`/`开头。

- 绝对路径：以根目录为起点，描述路径的一种写法。路径描述需要以`/`开头。

- 特殊路径符：
  
  - `.`：表示当前目录。如`cd ./Desktop`表示切换到当前目录下的Desktop目录，和`cd Desktop`效果一样。
  
  - `..`：表示上一级目录。比如`cd ..`即可切换到上一级目录，`cd ../..`切换到上二级的目录。
  
  - `~`：表示home目录。比如`cd ~`即可切换到home目录。`cd ~/Desktop`表示切换到home内的Desktop目录。

### 创建目录命令(mkdir)

mkdir是Make Directory的缩写。

- 作用：创建文件夹。

- 命令：`mkdir [option] 目录`。
  
  - 目录：如果只写文件夹名，则使用相对路径，在当前目录下创建文件夹；如果写全路径，则在指定路径下创建文件夹。
  
  - option：
    
    - `-p`：如果父目录不存在则自动创建，适用于创建多层级的目录。
  
  - 其它命令：通过`mkdir --help`命令查看。

```shell
[root@server7 test]# mkdir test02
[root@server7 test]# mkdir ~/test/test02/test03

[root@server7 test]# ls
Hello.java  test01  test02

[root@server7 test]# ls test02
test03
```

### 文件操作命令(touch、cat、more)

#### touch

- 作用：创建文件。

- 命令：`touch 路径`。
  
  - 参数表示要创建的文件路径。相对、绝对、特殊路径均可使用。

```shell
[root@server7 test]# touch t1.conf
[root@server7 test]# touch test02/t2.conf

[root@server7 test]# ls 
Hello.java  t1.conf  test01  test02

[root@server7 test]# ls test02/
t2.conf  test03
```

#### cat

- 作用：查看文件内容，一次全部显示出来。

- 命令：`cat 路径`。
  
  - 参数表示被查看的文件路径，相对、绝对、特殊路径均可使用。

```shell
[root@server7 test]# cat t1.conf 
Hello World.
```

#### more

- 作用：查看文件内容，如果文件内容较多，支持分页显示。

- 命令：`more 路径`。
  
  - 参数表示被查看的文件路径，相对、绝对、特殊路径均可使用。

```shell
[root@server7 test]# more t1.conf 
Hello World.
```

通过空格进行翻页。

### 文件操作命令(cp、mv)

#### cp

cp是Copy的缩写。

- 作用：复制文件/文件夹。

- 命令：`cp [option] source target`
  
  - option：
    
    - `-r`：递归复制目录及其子目录内的所有内容。
  
  - source：被复制的文件或文件夹。
  
  - target：目标路径。
  
  - 其它命令：通过`cp --help`命令查看。

```shell
[root@server7 test]# cp t1.conf t1.conf.copy
[root@server7 test]# cp test02/t2.conf test02/t2.conf.copy

[root@server7 test]# ls
Hello.java  t1.conf  t1.conf.copy  test01  test02

[root@server7 test]# ls test02/
t2.conf  t2.conf.copy  test03

[root@server7 test]# cp test02/ test01/
cp: 略过目录"test02/"

[root@server7 test]# cp -r test02/ test01/
```

#### mv

mv是move的缩写。

- 作用：移动文件或文件夹。

- 命令：`mv source target`。
  
  - source：要移动的文件或文件夹。
  
  - target：目标路径。如果目标不存在，则进行改名确保目标存在。

```shell
[root@server7 test]# ls
Hello.java  t1.conf  t1.conf.copy  test01  test02

[root@server7 test]# mv t1.conf t2.conf

[root@server7 test]# ls
Hello.java  t1.conf.copy  t2.conf  test01  test02

[root@server7 test]# mv t2.conf test01/t1.conf

[root@server7 test]# ls test01/
t1.conf  test02

[root@server7 test]# mv test01/ test02/test10

[root@server7 test]# ls test02/
t2.conf  t2.conf.copy  test01  test03  test10
```

#### rm

rm是remove的缩写。

- 作用：删除文件或文件夹。

- 命令：`rm [option] file`。
  
  - option：
    
    - `-f`：force，强制删除（不会有提示确认信息）
    
    - `-t`：递归地删除目录及其内容。
  
  - file：可以是文件或目录。可以有一个file或多个file。多个文件用空格隔开。
  
  - file支持通配符：`*`即文件模糊匹配。以什么开头、以什么结尾、包含什么内容。如`test*`、`*test`、`*test*`。

```shell
[root@server7 test]# ls
Hello.java  t1.conf.copy test02 test03

[root@server7 test]# ls test02/
t2.conf  t2.conf.copy  test01  test03  test10

[root@server7 test]# rm -rf test02/

[root@server7 test]# ls
Hello.java  t1.conf.copy  test03
```

谨慎使用如下命令：

```shell
rm -rf /

rm -rf /*
```

效果等同于在Windows中执行C盘格式化。

### 查找命令(which、find)

#### which

Linux命令实际上本体就是一个个二进制的可执行程序。

- 作用：查看Linux命令的程序文件的存放路径。

- 命令：`which 要查找的命令`。

```shell
[root@server7 test]# which ll
alias ll='ls -l --color=auto'
    /usr/bin/ls
[root@server7 test]# which cd
/usr/bin/cd
[root@server7 test]# which pwd
/usr/bin/pwd
[root@server7 test]# which touch
/usr/bin/touch
[root@server7 test]# which which
alias which='alias | /usr/bin/which --tty-only --read-alias --show-dot --show-tilde'
    /usr/bin/alias
    /usr/bin/which
```

#### find

默认路径为当前目录。

- 作用：搜索指定的文件。

- 命令：`find 起始路径 -name "filename"`。
  
  - `-name`：表示按照文件名的模式进行搜索。文件名是`"filename"`。
  
  - 查找文件名支持通配符。模糊匹配。

- `find 起始路径 -type d -iname "test02"`搜索文件夹。

- 按照文件大小查找文件：`find 起始路径 -size [+|-]n[KMG]`
  
  - `+|-`：+表示大于、-表示小于。
  
  - `n`：表示文件大小。
  
  - `KMG`：表示文件大小单位。

```shell
[root@server7 test]# ls
Hello.java  t1.conf.copy  test03

[root@server7 test]# find ./ -name "Hello.java"
./Hello.java

[root@server7 test]# find / -name "Hello.java"
# ... ...

[root@server7 test]# find ./ -name "*.java"
./Hello.java

[root@server7 test]# find ./ -size -10K
[root@server7 test]# find ./ -size +10M
[root@server7 test]# find ./ -size +1G
```

### grep、wc和管道符

#### grep

- 作用：从文件中通过正则表达式过滤文件行。

- 命令：`grep [option]... pattern [file]...`。
  
  - option：
    
    - `-n`：表示在结果中显示匹配的行的行号。
  
  - pattern：在每个 FILE 或是标准输入中查找 PATTERN。过滤的条件。
  
  - file：文件路径，表示要过滤内容的文件路径。如果为空，则配合管道符使用，作为内容输入端口。

```shell
[root@server7 test]# grep -n static grep_test.txt 
1:public static void 
2:public static int
3:public static long
4:public static String

[root@server7 test]# grep static grep_test.txt 
public static void 
public static int
public static long
public static String

[root@server7 test]# grep -n void grep_test.txt 
1:public static void 

[root@server7 test]# grep -n long grep_test.txt 
3:public static long
```

#### wc

- 作用：统计文件的行数、单词数量等。

- 命令：`wc [option] 文件...`。
  
  - option：
    
    - `-c`：统计字节数。
    
    - `-m`：统计字符数。
    
    - `-l`：统计行数。
    
    - `-w`：统计单词数量。（按空格划分）
  
  - 参数：文件路径，被统计的文件。

```shell
# 不加option，默认是 行数、单词数、字节数
[root@server7 test]# wc grep_test.txt 
  5  13 103 grep_test.txt

[root@server7 test]# wc -c grep_test.txt 
103 grep_test.txt

[root@server7 test]# wc -m grep_test.txt 
103 grep_test.txt

[root@server7 test]# wc -l grep_test.txt 
5 grep_test.txt

[root@server7 test]# wc -w grep_test.txt 
13 grep_test.txt
```

#### 管道符

管道符：`|`。

- 作用：将管道符左边命令的结果，作为右边命令的输入。

```shell
[root@server7 test]# cat grep_test.txt | grep void
public static void
```

`cat grep_test.txt`的输出结果，作为右边grep命令的输入。

### echo&tail&重定向符

#### echo

- 作用：在命令行输出指定内容。

- 命令：`echo 输出内容`。

- 带有空格或`\`等特殊符号的内容，建议使用双引号包围。空格后的内容容易被识别为参数2。

- 被``包围的内容，会被作为命令执行。

```shell
[root@server7 test]# echo Hello World
Hello World

[root@server7 test]# echo "Hello World"
Hello World

[root@server7 test]# echo `pwd`
/root/test
```

#### tail

- 作用：查看文件尾部内容，并跟踪文件的最新更改。

- 命令：`tail [option]... [文件]...`。
  
  - option：
    
    - `-f`：表示持续跟踪。
    
    - `-num`：表示查看尾部多少（从尾部开始向上num行），不填默认10行。
  
  - 参数：linux文件路径，表示被跟踪的文件路径。

```shell
[root@server7 test]# tail -f -100 test.txt
# ... ...

[root@server7 test]# tail -f -2 test.txt 
Hello World
Hello World

[root@server7 test]# tail -f -5 test.txt 
Hello World
Hello World
Hello World
Hello World
Hello World
```

#### 重定向符

- `>`：将左侧命令的结果，覆盖写入到符号右侧指定的文件中。

- `>>`：将左侧命令的结果，追加写入到符号右侧指定的文件中。

```shell
[root@server7 test]# echo "Hello World" > test.txt 

[root@server7 test]# cat test.txt 
Hello World

[root@server7 test]# echo "Hello World, Hello Hello" > test.txt 

[root@server7 test]# cat test.txt 
Hello World, Hello Hello

[root@server7 test]# echo "Hello Linux" >> test.txt 

[root@server7 test]# cat test.txt 
Hello World, Hello Hello
Hello Linux

[root@server7 test]# ls > test.txt 

[root@server7 test]# cat test.txt 
grep_test.txt
Hello.java
t1.conf.copy
test03
test.txt
```

不仅仅是使用echo，只要是产生结果的都能往右边写入。

### vi编辑器

vi/vim（visual interface）文本编辑器。vim兼容vi。

- 命令：`vi file`、`vim file`。
  
  - 如果文件不存在，那么此命令用于编辑新文件。
  
  - 如果文件存在，则编辑已有文件。

- 命令模式（command mode）：不能自由地进行文本编辑。以命令驱动执行不同的功能。

- 输入模式（insert mode）：编辑模式。可对文件进行自由编辑。按键盘`i`进入输入模式。

- 底线命令模式（last line mode）：以`:`开始，通常用于文件的保存、退出。

- 在任何情况下输入`esc`都能回到命令模式

#### 命令模式快捷键

| 命令                 | 描述                    |
|:------------------:|:---------------------:|
| `i`                | 在当前光标位置进入输入模式         |
| `a`                | 在当前光标位置之后，进入输入模式      |
| `I`                | 在当前行的开头，进入输入模式        |
| `A`                | 在当前行的结尾，进入输入模式        |
| `o`                | 在当前光标的下一行进入输入模式       |
| `O`                | 在当前光标的上一行进入输入模式       |
| `键盘上`、`键盘k`        | 向上移动光标                |
| `键盘下`、`键盘k`        | 向下移动光标                |
| `键盘左`、`键盘h`        | 向左移动光标                |
| `键盘右`、`键盘l`        | 向右移动光标                |
| `0`                | 移动光标到当前行的开头（字母上方的数字0） |
| `$`                | 移动光标到当前行的结尾           |
| `pageup`（`PgUp`）   | 向上翻页                  |
| `pagedown`（`PgDn`） | 向下翻页                  |
| `/`                | 进入搜索模式                |
| `n`                | 向下继续搜索                |
| `dd`               | 删除光标所在行的内容            |
| `ndd`              | n是数字，表示删除当前光标向下n行     |
| `yy`               | 复制当前行                 |
| `nyy`              | n是数字，表示复制当前光标向下n行     |
| p                  | 粘贴复制的内容               |
| u                  | 撤销修改                  |
| `ctrl + r`         | 反向撤销修改                |
| `gg`               | 移动光标到首行               |
| `G`                | 移动光标到行尾               |
| `dG`               | 从当前行开始，向下全部删除         |
| `dgg`              | 从当前行开始，向上全部删除         |
| `d$`               | 从当前光标开始，删除到结尾，包含光标处   |
| `d0`               | 从当前光标开始，删除到开头，不包含光标处  |

#### 底线命令模式

| 命令           | 描述                              |
| ------------ | ------------------------------- |
| `:wq`        | 保存并退出                           |
| `:q`         | 仅退出                             |
| `:q!`        | 强制退出                            |
| `:w`         | 仅保存                             |
| `:set nu`    | 显示行号                            |
| `:set paste` | 设置粘贴模式，适用于从外部复制的内容，不会产生格式的错乱之类的 |

## Linux用户和权限

Linux采用多用户的管理模式进行权限管理。

在Linux系统中，拥有最大权限的账户名为：root（超级管理员）。

使用命令`sudo -i`即可切换至root用户。使用`exit`命令即可退回到上一个用户。

### 用户、用户组

- 可以配置多个用户。

- 可以配置多个用户组。

- 用户可以加入到多个用户组中。

Linux中关于权限控制有2个级别：

- 针对用户的权限控制。

- 针对用户组的权限控制。

针对某个文件，可以控制用户的权限，也可以控制用户组的权限。

#### 用户组

- 创建用户组：`groupadd 用户组名`。

- 删除用户组：`groupdel 用户组名`。

#### 用户管理

- 创建用户：`useradd [option] 用户名`。
  
  - option：
    
    - `-g`：指定用户所属组，若不指定`-g`，则创建同名组并自动加入；指定`-g`需要组已存在。如已存在同名组，则必须指定`-g`。
    
    - `-d`：指定用户home路径，若不指定，则home目录默认在`/home/用户名`。

- 删除用户：`userdel [option] 用户名`。
  
  - option：
    
    - `-r`：删除用户的home目录，若不加`-r`参数，则删除用户时，home目录保留。

- 查看用户所属组：`id [用户名]`。
  
  - 参数：用户名，查看指定用户，若不提供则查看自身。

- 修改用户所属组：`usermod -aG 用户组 用户名`。将指定用户加入到指定用户组。
  
    `-aG`：表示追加到GROUPS，并不从其它组中删除此用户。
  
  - `-g`：强制使用 GROUP 为新主组。

- 其它命令：通过命令`usermod --help`查看。

- `getent`：查看当前系统中有哪些用户、组。`getent passwd`查看所以用户、`getent group`查看所有组。

```shell
[root@server7 test]# groupadd ceshi

[root@server7 test]# useradd test01 -g ceshi -d /home/test01

[root@server7 test]# su - test01

[test01@server7 ~]$ pwd
/home/test01

[test01@server7 ~]$ exit
登出

[root@server7 home]# ls
test01  root

[root@server7 home]# id test01
uid=1001(test01) gid=1002(ceshi) 组=1002(ceshi)

[root@server7 home]# groupadd dev

[root@server7 home]# usermod -aG dev test01

[root@server7 home]# id test01
uid=1001(test01) gid=1002(ceshi) 组=1002(ceshi),1003(dev)

[root@server7 home]# usermod -g dev test01

[root@server7 home]# id test01
uid=1001(test01) gid=1003(dev) 组=1003(dev)

[root@server7 home]# getent passwd
# ... ...

[root@server7 home]# getent passwd | grep test*
test01:x:1001:1003::/home/test01:/bin/bash
# 输出信息说明：用户名:密码(x)用户id:组id:描述信息:home目录:执行终端(默认bash)

[root@server7 home]# getent group | grep dev
dev:x:1003:test01
# 组名称:组认证(显示为x):组i:用户名称

[root@server7 home]# getent group | grep ceshi
ceshi:x:1002:
```

### 查看权限控制

通过`ls -l`命令可以以列表形式查看文件，并显示权限等信息：

```shell
[root@server7 test]# ls -l
总用量 16
-rw-r--r--. 1 root root  41 7月  24 20:53 01.txt
-rw-r--r--. 1 root root 103 7月  24 18:48 grep_test.txt
-rw-r--r--. 1 root root   0 7月  24 16:08 Hello.java
-rw-r--r--. 1 root root  13 7月  24 17:39 t1.conf.copy
drwxr-xr-x. 2 root root   6 7月  24 17:55 test03
-rw-r--r--. 1 root root 712 7月  24 20:08 test.txt
```

信息说明：

- 第一列：表示文件、文件夹的权限控制信息。

- 第三列：表示文件、文件夹所属用户。

- 第四列：表示文件、文件夹所属用户组。

权限分为10个槽位：

![](https://github.com/Doing-code/guide/blob/main/image/linux_权限槽位描述.png)

举例：`drwxr-xr-x`

- 这是一个文件夹，首字母d表示。

- 所属用户的权限是：rwx，可读、可写、可执行。

- 所属用户组的权限是：r-x，可读、不可写、可执行。

- 其它用户的权限是：r-x，可读、不可写、可执行。（非该文件的所属用户或所属用户组）

rwx表示什么意思呢？

- r表示读权限。
  
  - 针对文件表示可以查看文件内容。针对文件夹表示可以查看文件夹内容。如`ls`命令。

- w表示写权限。
  
  - 针对文件表示可以修改此文件。
  
  - 针对文件夹表示可以在文件夹内进行创建、删除、重命名等操作。

- x表示执行权限。
  
  - 针对文件表示可以将文件作为程序执行。
  
  - 针对文件夹表示可以切换目录。如`cd`命令。

### 修改权限控制

#### chmod

只有文件、文件夹的所属用户或root用户可以修改。

- 作用：修改文件、文件夹的权限信息。

- 命令：`chmod [option] 权限 file`。

## 附录

### 文件操作

#### rmdir

#### less

#### head
