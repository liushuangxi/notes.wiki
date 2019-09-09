## \.gitignore无效
<pre>
git update-index --assume-unchanged
</pre>

## 显示 某行变动历史
<pre>
git log test.php | grep commit | awk '{cmd="git show "$2;system(cmd)}' | grep line
</pre>