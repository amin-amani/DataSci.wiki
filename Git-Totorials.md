## what is git?

Git is a free and open source distributed version control system designed to handle everything from small to very large projects with speed 

and efficiency. Linus Torvalds, the creator of Linux, took the challenge into his own hands and disappeared over the weekend to emerge the 

following week with Git

popular version control software:
1. git 
1. cvs
1. svn
1. Mercurial

## init repository
```
git init .
```
## view repository health

```
git status
```
## add to stage
add a specific file

```
git add main.cpp
```
add all files 
```
git add . 
```
## commit

```
git commit -m "your message"
```
## create a branch
```
git checkout -b branchName
```
## checkout to branch and commits
```
git checkout branchName or commit hash 
```
## merge two branch

first go to the new destination branch and use this command

```
git merge jeff/feature2
```
## create a new annotated tag 

``` 
git tag -a v1.4 -m "my version 1.4"
```

## list all tags

```
git tag -l
```

## delete tag 

```
git tag -d v1.4-lw
```

## delete a branch localy
```
git branch -d <branch name>
git branch -d fix/authentication
```
## delete a branch remotely
```
git push origin <branch name>
git push origin --delete fix/authentication
```

# FAQ

* how to handle empty folders we want to keep

  add .gitkeep file inside folder

* how to remove the big file from commits and branches

  git filter-branch --force --index-filter 'git rm --cached --ignore-unmatch disk.img' --prune-empty --tag-name-filter cat -- --all