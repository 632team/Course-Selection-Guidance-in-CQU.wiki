1. 首先网页上fork
2. 然后`git clone git@github.com:username/proName`
3. 修改文件
4. `git diff`查看修改是否正确进行
5. 全部确认完毕后提交到本地仓库。`git add -A` 和 `git commit -m 'xxx'`
6. 从网页进入仓库。提交PR

PS：可以使用 `git fetch xxx` 更新分支xxx到最新版本。此时需要手动进行merge（`git merge origin master`）。这种做法比较安全