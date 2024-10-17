# [TIP] Useful Git 

* Git push tag

```
Git push --tag
```

* Remote branch checkout

```shell
Git remote update
Git checkout -t origin/sandbox-rick
```

* Delete Remote branch

```
git push origin --delete feat/changebatchapi
```

* all untracked files 

```shell
Git clean -df
```

* commit file list

```shell
git diff-tree —no-commit-id —name-only -r 8519a66faca46f47193f2bd9e90260174fcd60d6
git show —pretty=“” —name-only 8519a66faca46f47193f2bd9e90260174fcd60d6
```

* git pull another branch without switch branch

```shell
git fetch origin master:master
```

* git stash drop

```shell
git stash drop #순서대로 
git stash drop stash@{2} #specific
git stash apply stash@{0} #stash 비우지 않고 꺼내기

```

* git clean

```shell
git clean -n #정리 미리보기 
git clean -f #워킹디렉토리 정리
```

* Specify File Rollback 

```shell
git checkout <커밋아이디> <특정파일경로> #head 에서 하고 싶은경우 커맛아이디 생략
```

* Specify File Cancel Add

```shell
git reset HEAD <특정파일경로> 
```

* Commit Specific (feat. Cherrypick)
* 642865b2bqq
* q

```shell
git cherry-pick <커밋아이디>uuu
```

* Diff

```shell
git diff HEAD HEAD^1 # head , head 직전 commit
git diff <commit-A> <commit-B> # commit-A , commit-B
git diff --staged # 
```
 
* 변경내역

``` shell
git diff -h
```

* Branch 확인

``` shell
git branch -r #local 
git branch -a #local & remote
```

* Git Remote 확인

``` shell
git remote -v 
```

* Remote Branch Checkout

``` shell
git checkout -t origin/work-br
```

* Git log 

``` shell
git log --pretty --oneline --graph --stat -p #normal
git log --author=warpgate3 #warpgate3 작성한  
```

* Git Checkout Tag

``` shell
git checkout -b new-branch v2.0.0. # -b {브랜치명} {tagname}
```

* Commit 합치기

``` shell
git rebase -i HEAD~3 # 최근 3개의 commit 을 한개 commit 으로 변경
```

* 특정 commit 만 가져오기

``` shell
git cherry-pick {commit id}
```

* 특정 파일 변경 내역 확인

```shell
git log readme.md 
git log -p README.md # 파일 변경내역 포함
git log -p -5 readme.md # 출력라인 5개로 제한
```


- git 변경 파일 목록만 확인
```shell
$git show --name-only <commit-hash>
```


## Git Config 
* Log 

```shell
git config --global alias.rlog "log --pretty=format:'%C(yellow)%h %Cred%ci %Cblue%an%C(auto)%d %Creset%s' --date=short --graph --all"
```

- 특정파일 변경 무시하기
```shell
git update-index --assume-unchanged src/main/resources/application-planit.yml
```

- 특정파일 변경 무시 해제
```shell
git update-index --no-assume-unchanged src/main/resources/application-planit.yml
```

- 변경 추적 중단중 파일 조회
```shell
git ls-files -v | grep '^[a-z]'
```