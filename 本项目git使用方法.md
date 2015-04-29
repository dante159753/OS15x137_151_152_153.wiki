### 配置git用户名及邮箱

为了使git的历史更可读，请设置git的用户名和邮箱，执行：

    $ git config --global user.name zhangsan #将用户名设为 zhangsan
    $ git config --global user.email zhangsan@123.com #将用户邮箱设为 zhangsan@123.com

### 初始化git目录

在任意目录下执行 `git clone https://github.com/dante159753/OS15x137_151_152_153.git` 会在本目录下创建一个名为 `OS15x137_151_152_153` 的文件夹，github上的文件都被下载到此目录中

### 尝试修改

打开 `OS15x137_151_152_153` 目录下的 'README.md' (这是一个项目介绍的文本文件，任意文本编辑器都可以打开)，内容如下：
    
    This is a project for operating system course.

    author:

    * Yanzhao Wang

在author下面加上你的名字（前面加个星号），如：

    This is a project for operating system course.

    author:

    * Yanzhao Wang
    * Susan

然后保存文件，此时执行 `git status` 查看修改情况，显示如下：

    $ git status
    On branch master
    Changes not staged for commit:
      (use "git add <file>..." to update what will be committed)
      (use "git checkout -- <file>..." to discard changes in working directory)
    
    	modified:   README.md

    no changes added to commit (use "git add" and/or "git commit -a")

`modified` 后的文件即为当前已经被修改的文件，此时输入 `git diff` ，可以查看修改的具体内容：

	$ git diff
	diff --git a/README.md b/README.md
	index 10732b0..4c1cd9f 100644
	--- a/README.md
	+++ b/README.md
	@@ -3,3 +3,4 @@ This is a project for operating system course.
	 author:
	 
	 * Yanzhao Wang
	+* Susan

前面一部分是被修改的文件的信息，下面的是文件的内容，前面带`+`的是增加的行，前面带`-`的是删除的行（这里并没有删除）


### 本地提交

现在文件虽然被修改，但是并没有被git记录。使用 `git add + 文件名` 可以将文件加入_待提交列表_，在这里是输入 `git add README.md`

执行完成后再次键入 'git status' ，信息变为：

	$ git status
	On branch master
	Changes to be committed:
	  (use "git reset HEAD <file>..." to unstage)
	
		modified:   README.md
	
注意 `Changes not staged for commit:` 已经变为 `Changes to be committed:` ，文件被移入待提交区域。可以分次添加多个文件到待提交区域

但此时文件依然没有被git保存。要提交版本以被git记录，输入 `git commit -m 'add author'` ，这里 `-m` 参数表示添加提交信息，之后的字符串为要添加的信息，__请在以后的每个提交中输入有意义的提交信息__（中文亦可）

命令执行完成之后，在待提交区域的修改将被git记录，但此时只有你的电脑上保存了此次修改，还需要提交到github服务器上才可以被别人看到（等会再介绍）

### 查看提交历史

执行 `git log` 来查看提交历史：

	$ git log
	commit 70ecba92d06f427e9b16b83c72d20d7e91bbb665
	Author: Wangyan Zhao <wyz159753@gmail.com>
	Date:   Wed Apr 29 09:28:49 2015 +0800
	
	    add author
	
	commit 1613e4c928c9f2b00f5d39b9898c226de8d80fbe
	Author: Wangyan Zhao <wyz159753@gmail.com>
	Date:   Wed Apr 29 09:07:38 2015 +0800
	
	    init project
	
	commit f5700df77383051ab0378c7b943651d33951b4d3
	Author: Wangyan Zhao <wyz159753@gmail.com>
	Date:   Mon Apr 13 14:49:55 2015 +0800
	
	    init

`commit`为提交的标识码，`date`下面的为作者输入的提交信息

如果提交信息超过了一屏，命令行最底行会变成一个冒号，此时可以使用 `u`来上翻(up), `d`来下翻(down), `q`来退出(quit)浏览模式

### 将本地的提交内容与服务器同步

## 下载提交

向服务器上传本地的提交时，git要求本地已经有服务器上的全部内容，也就是说服务器上的所有提交都已经被下载到本地。通过'git pull origin master` 获取服务器上所有提交，完成之后，你的本地已经有了服务器上的所有提交，其他人的最新更改将被合并到你的目录中

## 上传提交

下载完成提交之后，服务器上依然没有你对README.md的更改，要上传你的更改，使用 `git push origin master`。
git会输出一些上传的信息，如果里面没有有关错误的字眼的话，你的上传已经完成，可以到github网站[本项目](https://github.com/dante159753/OS15x137_151_152_153)的介绍处看到你的更改

### git的路还有很长啊骚年

上面的是最最基本的git技能，只会这些可以勉强用，但是很容易坑队友，搞不好就把什么改坏了。你起码还要学会分支和版本回退相关的姿势

推荐阅读

* [官方文档](http://git-scm.com/book/zh/v1/%E8%B5%B7%E6%AD%A)
* [git magic](http://www-cs-students.stanford.edu/~blynn/gitmagic/intl/zh_cn/index.html)
