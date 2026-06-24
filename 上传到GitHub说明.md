# 上传到 GitHub 说明

目标仓库名称：

```text
四川大学生物分离工程复习资料
```

## 方法一：用 Git 命令上传

1. 在 GitHub 新建一个空仓库，仓库名填：

```text
四川大学生物分离工程复习资料
```

如果 GitHub 不接受中文仓库名，可以用：

```text
SCU-Bioseparation-Engineering-Review
```

然后把仓库 Description 写成：

```text
四川大学生物分离工程复习资料：给四川大学学习生物分离工程课程的同学使用，其他学校也可参考。
```

2. 不要勾选自动添加 README、.gitignore、LICENSE，因为本地项目里已经有了。

3. 在本地执行：

```bash
cd /d D:\CodexData\outputs\四川大学生物分离工程复习资料
git remote add origin https://github.com/你的用户名/四川大学生物分离工程复习资料.git
git push -u origin main
```

如果你使用的是英文仓库名，则把上面的远程地址改成：

```bash
git remote add origin https://github.com/你的用户名/SCU-Bioseparation-Engineering-Review.git
git push -u origin main
```

## 方法二：网页上传 zip

如果不想用命令行：

1. 打开 GitHub，创建新仓库。
2. 点击 `Add file` -> `Upload files`。
3. 上传项目文件夹里的内容，或上传同级目录中的 zip 包。
4. 提交信息写：

```text
整理生物分离工程复习资料项目
```

## 当前项目说明

当前公开版项目已经排除了：

- 课程 PPT 原件
- 教材整页扫描原图
- 原始照片目录

保留了：

- 整理版复习资料
- 章节习题详解
- 公式与索引
- 手写答案/手写笔记 PDF
- README 项目说明

