## what is git?

popular version control softwares:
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

## delete tag 

```
git tag -d v1.4-lw
```
# FAQ

* how to handle empty folders we want to keep

  add .gitkeep file inside folder

* how to remove the big file from commits and branches

  git filter-branch --force --index-filter 'git rm --cached --ignore-unmatch disk.img' --prune-empty --tag-name-filter cat -- --all