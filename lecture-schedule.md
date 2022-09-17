## W01
- 강의계획과 평가방법 소개
- 수업 전 설문 조사
- 공유 문서 초기화
- Basic command on Linux 

## W02
- 버전관리와 깃 개요
- 깃 설정과 기본 명령어
- 실습: config add commit log
  - A: 모듈4까지
  - B: 모듈5까지
  - log: 해당 커밋(없으면 HEAD)부터 이전의 모든 커밋 표시 
  - show: 해당 커밋(없으면 HEAD), 하나의 파일 변화 등의 자세한 정보 표시
- 저장소 생성과 add, commit 등에서 오류가 발생하는 있는 설정
  ```bash
     $ git config --global user.name hskang
     $ git config --global user.email hskang@dongyang.ac.kr
     $ git config --global core.autocrlf true
  ```
- 저장소의 기본 브랜치 이름을 main으로 지정하고 윈도 newline의 경고가 발생하지 않도록 하는 설정
  ```bash
     $ git config --global core.safecrlf false
     $ git config --global init.defaultbranch main
  ```
- git bash에서의 기본 편집기 설정
  ```bash
     $ git config --global core.editor notepad
     $ git config --global core.editor 'code --wait'
  ```
## W03
-
- 3교시
  - PAT 생성, 자신 깃허브 클론과 push, 자기성찰  
- 가장 처음 push 명령, 암호 지정
  ```bash
     $ git push -u https://{token}@github.com/{username}/{repo_name}.git
     $ git push -u https://ghp_GeU8yVKNmKdIpZ787LHDb6HARqF8h@github.com/lee7py/Python-Programming.git
  ```
- 현재 브랜치 이름을 main 수정
  ```bash
     $ git branch -M main
  ```



## W04
-
-
-

## W05
-
-
-

## W06
-
-
-

## W07
-
-
-

## W08
-
-
-

## W09
-
-
-

## W10
-
-
-

## W11
-
-
-

## W12
-
-
-

## W13
-
-
-

## W14
-
-
-

## W15
-
-
-

