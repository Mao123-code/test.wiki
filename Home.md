Welcome to the test wiki!
测试测试测试
1.在本地git bash上，将需上传的文件夹初始化成git仓库；
定位到需上传的目标文件夹，cd //
git init
2.将目标文件夹代码添加到暂缓区 git add . //git status
3.将目标文件夹代码提交到本地仓库
git config --global user.name "your github name"
git config --global user.email "your github email"
git commit -m 'first_submit'
4.在github上创建目标仓库
5.本地仓库与远程仓库建立连接，并传输文件
git remote add origin https://XXX.git
