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


터미널

 ls -alSh
파일 용량별로 정렬 해서 보기