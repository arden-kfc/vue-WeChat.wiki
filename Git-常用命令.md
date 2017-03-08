```bash
git init                                                  # 初始化本地git仓库（创建新仓库）

git clone git+ssh://git@192.168.53.168/VT.git             # clone远程仓库

git status                                                # 查看当前版本状态（是否修改）

git add .                                                 # 增加当前子目录下所有更改过的文件

git commit -m 'xxx'                                       # 提交 备注为xxx

git rm xxx                                                # 删除文件xxx

git log                                                   # 显示提交日志

git checkout xxx                                          # 切换到分支xxx

git push origin master                                    # 将当前分支push到远程master分支

git pull origin master                                    # 获取远程分支master并merge到当前分支

git reset --hard HEAD                                     # 将当前版本重置为HEAD（通常用于merge失败回退）

```