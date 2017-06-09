# Git 설정
* 사용자 이름, 메일주소 설정
  ```
   $ git config --global user.name <username>
   $ git config --global user.email <mailaddress>
  ```
* 설정 목록 확인
  ```
   $ git config --global --list
  ```
# Git Branch
* remote에 있는 feature/new라는 branch를 local로 다운받기
  ```
  $ git checkout feature/new
  ```
* local에 있는 feature/new라는 branch 업데이트 하기
  ```
  $ git pull origin feature/new
  ```
* local에 있는 feature/new라는 branch를 remote로 저장하기
  ```
  $ git push origin feature/new
  ```
* local에 있는 feature/new라는 branch를 remote로 강제로 저장하기
  ```
  $ git push origin feature/new -f
  ```
* local에서 feature/new라는 새로운 branch 만들기
  ```
  $ git branch feature/new
  ```
* local에서 feature/new라는 새로운 branch를 만들면서 이동하기
  ```
  $ git checkout -b feature/new
  ```
* local에서 feature/new라는 비어있는 branch를 만들면서 이동한다음 local 파일 삭제하기
  ```
  $ git checkout --orphan feature/new
  $ git rm -rf .
  ```
<!-- http://gitlab2.uit.nhncorp.com/hello/event -->
* local에 있는 branch 목록 보기
  ```
  $ git branch -l
  ```
* remote에 있는 branch 목록 보기
  ```
  $ git branch -r
  ```
* local, remote에 있는 모든 branch 목록 보기
  ```
  $ git branch -a
  ```
* local에서 이전 remote branch 목록 최신화 하기
  ```
  $ git fetch -p
  ```
* local에서 feature/new라는 branch를 feature/main이라는 branch로 이름 변경하기
  ```
  $ git branch -m feature/new feature/main
  ```
* local에서 만든 feature/new라는 branch 삭제
  ```
  $ git branch -d feature/new
  ```

* remote에 있는 feature/new라는 branch 삭제
  ```
  $ git push --delete origin feature/new
  ```
  or

  ```
  $ git push origin :feature/new
  ```