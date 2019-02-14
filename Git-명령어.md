# 목차
- [Git 설정](Git-명령어#git-설정)
- [Git 기초](Git-명령어#git-기초)
- [Git Commit](Git-명령어#git-commit)
- [Git Reset](Git-명령어#git-reset)
- [Git Branch](Git-명령어#git-branch)
- [Git Stash](#Git-명령어#git-stash)
- [Git Reflog](#Git-명령어#git-reflog)
- [Git 수정한 것 되돌리기](#Git-명령어#git-수정한-것-되돌리기)
- [Git 맞춤 구성](#Git-명령어#git-맞춤-구성)

# Git 설정
* 사용자 이름, 메일주소 설정하기
  ```bash
   #글로벌 설정
   $ git config --global user.name <username>
   $ git config --global user.email <mailaddress>

   #로컬 설정
   $ git config --local user.name <username> 
   $ git config --local user.email <mailaddress>
  ```
* 편집기 설정하기
  ```bash
  #글로벌 설정
  $ git config --global core.editor <editor>

  #로컬 설정
  $ git config --local core.editor <editor>
  ```
* 설정 목록 확인하기
  ```bash
   #글로벌 설정
   $ git config --global --list
  
   #로컬 설정
   $ git config --local --list
  ```

# Git 기초
* 기존 디렉토리를 Git 저장소로 만들기
	```bash
	$ git init
	```
* README.md라는 파일 추적하기
	```bash
	$ git add README.md
	```
* README.md 라는 파일이 추가되었는지 상태 확인하기
	```bash
	$ git status
	```

# Git Commit
* 메시지+커밋하기
	```bash
	$ git commit -m "initial project version"
	```
* 저장소 파일 모두+메시지+커밋하기
	```bash
	$ git commit -a -m  "conflict resolved"
	```
* 마지막 커밋 메시지 수정하기
  ```bash
  $ git commit --amend #마지막 커밋 메시지 편집기로 열기
  $ git push origin feature/new -f #push를 했을 경우 마지막 커밋 메시지 remote에 강제로 덮어쓰기
  ```

# Git Reset
* add 취소하기
  ```bash
  $ git reset HEAD
  ```
* pull, merge 취소하기
  ```bash
  $ git reset --hard ORIG_HEAD 
  ```
  or

  ```bash
  $ git reset --merge ORIG_HEAD
  #변경 사항 유지할 때
  ```
* 이전 commit 취소하기
  ```bash
  $ git reset --hard @^
  ```
* push 취소하기
  ```bash
  $ git reset HEAD^
  $ git push origin <branch> -f
  ```

# Git Branch
* remote에 있는 feature/new라는 branch를 local로 다운받기
  ```bash
  $ git checkout feature/new
  ```
* local에 있는 feature/new라는 branch 업데이트 하기
  ```bash
  $ git pull origin feature/new
  ```
* local에 있는 feature/new라는 branch를 remote로 저장하기
  ```bash
  $ git push origin feature/new
  ```
* local에 있는 feature/new라는 branch를 remote로 강제로 저장하기
  ```bash
  $ git push origin feature/new -f
  ```
* local에서 feature/new라는 새로운 branch 만들기
  ```bash
  $ git branch feature/new
  ```
* local에서 feature/new라는 새로운 branch를 만들면서 이동하기
  ```bash
  $ git checkout -b feature/new
  ```
* local에서 feature/new라는 비어있는 branch를 만들면서 이동한다음 local 파일 삭제하기
  ```bash
  $ git checkout --orphan feature/new
  $ git rm -rf .
  ```
<!-- http://gitlab2.uit.nhncorp.com/hello/event -->
* local에 있는 branch 목록 보기
  ```bash
  $ git branch -l
  ```
* remote에 있는 branch 목록 보기
  ```bash
  $ git branch -r
  ```
* local, remote에 있는 모든 branch 목록 보기
  ```bash
  $ git branch -a
  ```
* local에서 이전 remote branch 목록 최신화 하기
  ```bash
  $ git fetch -p
  ```
* local에서 feature/new라는 branch를 feature/main이라는 branch로 이름 변경하기
  ```bash
  $ git branch -m feature/new feature/main
  ```
* local에서 만든 feature/new라는 branch 삭제 하기: Merge 하지 않은 branch는 삭제되지 않는다
  ```bash
  $ git branch -d feature/new
  ```
* local에서 만든 feature/new라는 branch 강제 삭제 하기: Merge 여부에 상관없이 branch를 강제 삭제한다
  ```bash
  $ git branch -D feature/new
  ```
* remote에 있는 feature/new라는 branch 삭제
  ```bash
  $ git push --delete origin feature/new
  ```
  or

  ```bash
  $ git push origin :feature/new
  ```

# Git Stash
> 아직 끝나지 않은 수정사항을 스택에 잠시 저장했다가 나중에 다시 적용

  ```bash
  $ git stash #하던일 저장하기
  $ git stash list #하던일 저장한 목록보기
  $ git stash pop #최근에 stash 한것 다시 불러오기(stash list에서 제거됨)
  $ git stash apply stash@{0} #해당 stash 불러오기(stash list에서 유지됨)
  $ git stash drop stash@{0} #해당 stash 제거
  $ git stash clear #전체 stash 제거
  ```


# Git Reflog
* 브랜치와 HEAD에서 몇 달동안 커밋한 모든 기록 보기
  ```bash
  $ git reflog
  ```

# Git 수정한 것 되돌리기
* repository 내 모든 수정 되돌리기
  ```bash
  $ cd {repository_root_dir}
  $ git checkout .
  ```

* 특정 폴더 아래의 모든 수정 되돌리기
  ```bash
  $ git checkout {dir}
  ```

* 특정 파일의 수정 되돌리기
  ```bash
  $ git checkout {file_name}
  ```

* git add 명령으로 stage에 올린 경우
  ```bash
  $ git reset
  ```

* git commit을 한 경우 commit 내용을 없애고 이전 상태로 원복
  ```bash
  $ git reset --hard HEAD^
  ```

* git commit을 한 경우 commit은 취소하고 commit 했던 내용은 남기고 unstaged 상태로 만들기
  ```bash
  $ git reset HEAD^
  ```

* git commit을 한 경우 commit은 취소하고 commit 했던 내용은 남기고 staged 상태로 만들기
  ```bash
  $ git reset --soft HEAD^
  ```

* 모든 untracked 파일들을 지우기
  ```bash
  $ git clean -fdx
  ```

* git push를 한 경우 remote repository도 이전으로 되돌리기
  ```bash
  $ git reset HEAD^  #local repository에서 commit을 하나 되돌림
  $ git commit -m "..."  #되돌린 것으로 commit
  $ git push origin +master #remote repository를 강제로 revert
  ```

# Git 맞춤 구성 
* 기존 remote를 새로운 remote로 변경하기
  ```bash
  $ git remote -v
  # 기존 remote 확인하기
  
  origin http://github.com/…/change.git (fetch)
  origin http://github.com/…/change.git (push)
  
  $ git remote set-url origin https://github.com/…/changed.git
  # 기존 remote를 새로운 remote로 변경하기
  
  git remote -v
  # 새로운 remote 확인하기

  origin https://github.com/…/changed.git (fetch)
  origin https://github.com/…/changed.git (push)

  $ git push origin master
  # 새로운 remote로 저장하기
  ```

* 기존 remote의 모든 commit, tags, branches를 새로운 remote로 복제하기
  ```bash
  $ git clone --mirror http://github.com/…/mirror.git
  # 기존 remote의 미러 복제본을 local로 복사하기

  $ cd mirror.git
  # 기존 remote 미러 복제본 디렉터리로 이동하기

  $ git remote set-url --push origin http://github.com/…/mirrored.git
  # 기존 remote 미러 복제본의 저장 위치를 새로운 remote로 설정하기

  $ git push --mirror
  # 기존 remote 미러 복제본을 새로운 remote로 저장하기

  $ cd ..
  # 상위 디렉터리로 이동하기

  $ rm -r mirror.git
  # 기존 remote 미러 복제본을 local에서 삭제하기

  $ git clone http://github.com/…/mirrored.git
  # 새로운 remote의 모든 내용을 local로 복사하기
  ```

* 추적하지 않는 untracked files 삭제하기
  ```bash
  $ git clean -f
  # untracked 파일 지우기

  $ git clean -fd
  # untracked 파일 및 디렉터리까지 지우기

  $ git clean -fd --dry-run
  # untracked 파일 삭제전 미리 확인 하기
  ```