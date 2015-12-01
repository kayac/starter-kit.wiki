## How to Start Project

リポジトリ初期化
```
git clone https://github.com/kayac/starter-kit.git sample-project
rm -rf .git
git init
git add --all
git commit -am "init"
```

リモートにpushする
```
git remote add master {新規プロジェクトのリポジトリ}
git push origin master
```