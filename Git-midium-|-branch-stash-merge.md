<hr>

## 브랜치

<hr>

# stash 
## stash 개요와 필요성
작업하던 중에 디버그 수정과 같은 다급한 다른 요청이 들어와서 잠시 브랜치를 변경해야 할 일이 생겼다고 하자. 바로 전에 커밋을 했다면 문제가 없지만 그렇지 않다면 브랜치 이동이 쉽지 않다. 이런 경우, 현재 브랜치에서 작업 내용을 임시로 저장할 수 있는 stash 기능이 요긴하다. 명령 stash로 작업 영역과 스테이지 영역을 스택(stack) 구조에 임시로 저장할 수 있다. Modified이면서 Tracked 상태인 파일과 Staging Area에 있는 파일들을 보관할 수 있다. 옵션 -u로 untracked 파일도 저장 가능하다. 

stash는 다음 경우에 할 수 없다.
- 커밋한 내용이 없는 경우
- 작업 공간이 깨끗한(clean) 경우

저장소 gstash를 만들어 파일 main.md 생성 커밋을 하자.

```bash
파이썬@DESKTOP-8TN3J1L MINGW64 /c/OSS/git/stsh
$ git init gstash
Initialized empty Git repository in C:/OSS/git/stsh/gstash/.git/

파이썬@DESKTOP-8TN3J1L MINGW64 /c/OSS/git/stsh
$ cd gstash

파이썬@DESKTOP-8TN3J1L MINGW64 /c/OSS/git/stsh/gstash (main)
$ echo p > main.md

파이썬@DESKTOP-8TN3J1L MINGW64 /c/OSS/git/stsh/gstash (main)
$ git add main.md
warning: in the working copy of 'main.md', LF will be replaced by CRLF the next time Git touches it

파이썬@DESKTOP-8TN3J1L MINGW64 /c/OSS/git/stsh/gstash (main)
$ git commit -m 'M1'
[main (root-commit) 2014bc9] M1
 1 file changed, 1 insertion(+)
 create mode 100644 main.md
```

커밋 이후 작업 공간이 깨끗한 상태에서는 stash를 할 수 없다.  

```
파이썬@DESKTOP-8TN3J1L MINGW64 /c/OSS/git/stsh/gstash (main)
$ git status -s

파이썬@DESKTOP-8TN3J1L MINGW64 /c/OSS/git/stsh/gstash (main)
$ git stash
No local changes to save
```

이제 파일 main.md를 수정한 후 stash로 임시 스택에 저장하자. 

```
파이썬@DESKTOP-8TN3J1L MINGW64 /c/OSS/git/stsh/gstash (main)
$ git status -s

파이썬@DESKTOP-8TN3J1L MINGW64 /c/OSS/git/stsh/gstash (main)
$ echo q >> main.md

파이썬@DESKTOP-8TN3J1L MINGW64 /c/OSS/git/stsh/gstash (main)
$ git status -s
 M main.md

파이썬@DESKTOP-8TN3J1L MINGW64 /c/OSS/git/stsh/gstash (main)
$ git stash
Saved working directory and index state WIP on main: 2014bc9 M1

파이썬@DESKTOP-8TN3J1L MINGW64 /c/OSS/git/stsh/gstash (main)
$ git status
On branch main
nothing to commit, working tree clean
```

임시 스택에 저장 전의 상태는 [ M]이며 다음과 같다. 

작업 공간 | 스테이지 영역 | 깃 저장소
--|--|--
p<br>q | p | p

저장 후는 다시 작업 공간과 스테이지 영역이 같은 깨끗한 다음 상태임을 알 수 있다. 
작업 공간 | 스테이지 영역 | 깃 저장소
--|--|--
p | p | p

스택 구조의 임시로 저장된 stash 목록은 stash list로, 제세한 정보는 stash show로 확인할 수 있다.  
```
파이썬@DESKTOP-8TN3J1L MINGW64 /c/OSS/git/stsh/gstash (main)
$ git stash list
stash@{0}: WIP on main: 2014bc9 M1

파이썬@DESKTOP-8TN3J1L MINGW64 /c/OSS/git/stsh/gstash (main)
$ git stash show
 main.md | 1 +
 1 file changed, 1 insertion(+)
```

현재 stash로 임시 저장된 작업 영역과 스테이지 영역 내용은 다음과 같다.

작업 공간 | 스테이지 영역 
--|--
pq | p 

명령 stash apply로 최근 stash로 작업 영역을 수정할 수 있다.

```
파이썬@DESKTOP-8TN3J1L MINGW64 /c/OSS/git/stsh/gstash (main)
$ git stash apply
On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   main.md

no changes added to commit (use "git add" and/or "git commit -a")
```

다시 이전의 상태로 된 것을 볼 수 있다. 스태시 목록은 여전히 남아있다.

```
파이썬@DESKTOP-8TN3J1L MINGW64 /c/OSS/git/stsh/gstash (main)
$ git status -s
 M main.md

파이썬@DESKTOP-8TN3J1L MINGW64 /c/OSS/git/stsh/gstash (main)
$ git stash list
stash@{0}: WIP on main: 2014bc9 M1
```




<hr>

<hr>

예제 프로젝트를 하나 살펴보자. 파일을 두 개 수정하고 그 중 하나는 Staging Area에 추가한다. 그리고 git status 명령을 실행하면 아래와 같은 결과를 볼 수 있다.

$ git status
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

  modified:   index.html

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

  modified:   lib/simplegit.rb

이제 브랜치를 변경해 보자. 아직 작업 중인 파일은 커밋할 게 아니라서 모두 Stash 한다. git stash 나 git stash save 를 실행하면 스택에 새로운 Stash가 만들어진다.

$ git stash
Saved working directory and index state \
  "WIP on master: 049d078 added the index file"
HEAD is now at 049d078 added the index file
(To restore them type "git stash apply")
대신 워킹 디렉토리는 깨끗해졌다.

$ git status
# On branch master
nothing to commit, working directory clean
이제 아무 브랜치나 골라서 쉽게 바꿀 수 있다. 수정하던 것을 스택에 저장했다. 아래와 같이 git stash list 를 사용하여 저장한 Stash를 확인한다.