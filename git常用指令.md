---
typora-copy-images-to: upload
---

# 初始使用指南

## 生成（配置）SSH

git客户端安装后，如何和远程仓库，如github连接呢？

本文使用SSH。生成（配置）SSH

1.  **用户名**

```
git config --global user.name "注册名"
```

![](https://i-blog.csdnimg.cn/blog_migrate/7570477e9e36e861e15d9712e5021d41.png)

2.    **邮箱**

```
git config --global user.email "注册邮箱"
```

![](https://i-blog.csdnimg.cn/blog_migrate/a701a3430d320f04bdbe61a0e45a45b9.png)

3.   **生成SSH（以有SSH可以跳过这一步）**

```
ssh-keygen -t rsa -C "自己的邮箱"
```

![](https://i-blog.csdnimg.cn/blog_migrate/18b9d0be7543bc4509e067acd7191275.png)

SSH文件存放在C:/User/用户/.ssh下，id_rsa为私钥，id_rsa.pub为公钥。

![image-20240730174816673](../../file_pic/image-20240730174816673.png)

4. **github配置SSH**
   打开id_rsa.pub文件，全选，复制全文

![image-20240730175108035](../../file_pic/image-20240730175108035.png)

登录github，进入Settings，再点击里面的SSH and GPG KEYS ==> New SSH key

![](https://i-blog.csdnimg.cn/blog_migrate/e5c3539a5805dd7ad2b2635be9c3dc52.png)

5.  **测试SSH连接**

```
ssh -T git@github.com
```

![image-20240730175344412](../../file_pic/image-20240730175344412.png)











## 推送文件至远程仓库

### 方法1

1. **首先创建一个本地的版本库，即文件夹 ，进入该文件夹打开Git Bash Here**

通过命令git init把这个文件夹变成Git可管理的仓库，这时目录下多了个.git文件夹，它是Git用来跟踪和管理版本库的。

```
git init
```







2. **克隆仓库（如果尚未克隆）： 如果之前没有克隆 i仓库，需要先克隆：**

仓库

```
git clone https://github.com/<username>/<repository>.git
```

wiki仓库

```
git clone https://github.com/<username>/<repository>.wiki.git
```

3. **把想要上传到github上的文件目录粘到这个本地Git仓库里面**







4. **进入仓库打开Git Bash Here**

可先查看哪些文件做了更改

使用`git status`查看当前仓库的状态，了解哪些文件被修改了。

```
git status
```







5. **添加更改**：使用`git add`命令将你想要上传的更改添加到暂存区。

```
git add <文件名或路径>
```







6. **提交更改**：使用`git commit`命令提交你的更改，并添加提交信息。

```
git commit -m "提交信息：描述你的更改"
```





7. **拉取远程更改**（如果需要）：如果你想要确保你的本地仓库是最新的，可以拉取远程仓库的更改。

```
git pull origin <分支名>
```

**推送更改**

```
git push origin <分支名>
```

```
git push
```







### 方法2

1. **创建SSH KEY**



2. **在Github上创建好Git仓库之后就可以和本地仓库进行关联了，git remote add origin 仓库地址**

```
git remote add origin 
```

![image-20240730183251750](../../file_pic/image-20240730183251750.png)

此处我已经创建





3. **关联好之后我们就可以把本地库的所有内容推送到远程仓库了，输入指令**

```
git push -u origin master
```

新建的远程仓库是空的，所以要加上 **-u** 这个参数。

等远程仓库里面有了内容之后，下次再从本地库上传内容的时候就不用加 -u 了