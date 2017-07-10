# Git 설정
* 사용자 이름, 메일주소 설정
  ```bash
   $ git config --global user.name <username>
   $ git config --global user.email <mailaddress>
  ```
* 설정 목록 확인
  ```bash
   $ git config --global --list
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
* local에서 만든 feature/new라는 branch 삭제
  ```bash
  $ git branch -d feature/new
  ```

* remote에 있는 feature/new라는 branch 삭제
  ```bash
  $ git push --delete origin feature/new
  ```
  or

  ```bash
  $ git push origin :feature/new
  ```
# Git 맞춤 구성 

* 저장소의 모든 참조 복제하기(commit, tags, branches)
```bash
$ git clone --mirror http://github.com/…/mirror.git
# remote 미러 복제본 만들기

$ cd mirror.git
# remote 미러 복제본 디렉토리로 이동하기

$ git remote set-url --push origin http://github.com/…/mirrored.git
# remote 미러 복제본의 저장 위치를 새로 만든 remote로 설정하기

$ git push --mirror
# remote 미러 복제본을 새로 만든 remote로 저장하기

$ cd ..
# 상위 폴더로 이동하기

$ rm -r mirror.git
# remote 미러 복제본 폴더 삭제하기

$ git clone http://github.com/…/mirrored.git
# 새로 만든 remote 복제본 만들기
```


```bash
$ git remote -v
# 기존 remote URL 확인하기
origin  http://gitlab2.uit.nhncorp.com/example.git (fetch)
origin  http://gitlab2.uit.nhncorp.com/example.git (push)

$ git remote set-url origin https://oss.navercorp.com/UITDEV/…git
# 기존 GitLab의 원격 저장소 URL를 OSS 원격 저장소 URL로 변경

$ git remote -v
# 변경된 OSS의 원격 저장소 URL 확인
origin  https://oss.navercorp.com/UIDEV/example.git (fetch)
origin  https://oss.navercorp.com/UIDEV/example.git (push)

$ git push origin develop
# 로컬에 있는 Branch(develop)를 OSS의 원격 저장소로 저장
```