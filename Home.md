git

git submodule add <rpository>[path]

이미 추가된 파일 ignore

git rm -r —cached .
git add .
git commit -m “my msg”
git push



유용한 깃 alias

alias.alias config --get-regexp ^alias.
alias.logg log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit
alias.logs log --color --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit


올라간 파일 ignore alias

git rm --cached .idea/

echo '.idea' >> .gitignore

git add .gitignore

git commit -m "Removed .idea files"

git push origin <branch>


---
## git 100mb

#### 레퍼런스
https://help.github.com/en/github/managing-large-files/versioning-large-files

```
$ git lfs install
```
아래처럼 나올 거임

> Updated pre-push hook.

> Git LFS initialized.

//100 이상의 .exe 가 추가되어 잇는 상태에서 아래
```
$ git lfs track “*.exe”
```

> Tracking *.exe


add 하기전이면 여기서 끝난다.

만약 전에 add 한적이 있다면 조금 더 골치아픔.

만약 전에 커밋한 적이 있다면 여전히 에러

기존 Commit에서 100MB보다 큰 파일의 로그를 강제로 없애줘야 한다.

BFG Repo-Cleaner 를 이용하면 그 작업을 손쉽게 적용할 수 있다.

https://rtyley.github.io/bfg-repo-cleaner/

```
$ java -jar bfg-x.x.x.jar --strip-blobs-bigger-than 100M
```
(...)

Deleted files

    — — — — — — -

    Filename Git id

    — — — — — — — — — — — — — — 

    ***.exe | c304fcfb (120.9 MB)

(...)

warning 이 뜰 경우
```
$ git repack && git gc
```

> Counting objects: 3002, done.

(...)

그리고 다시 bfg 시도

---



# 터미널
```
ls -alSh
```
파일 용량별로 정렬 해서 보기


