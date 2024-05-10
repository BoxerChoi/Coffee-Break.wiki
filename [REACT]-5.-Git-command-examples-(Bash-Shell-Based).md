Before using GitHub, You need to generate public/private rsa key pair and apply it in your account setting.
The key will be used to authenticate while using your own git repos.

(Creating a test file(readme.md) and push it into my repos)
$ git init
$ echo "test123" >> readme.md
$ git add readme.md
$ git status
$ git commit -m "commit test"
$ git remote add origin git@github.com:BoxerChoi/React.git
$ git branch -M main
$ git push -u origin main

(Creating a new branch and delete it)
$ git branch -M main2
$ git status
$ git checkout main
$ git branch -d main2
$ git push -d origin main2