## W01
- 강의계획과 평가방법 소개
- 수업 전 설문 조사
- Basic command on Linux 
- 공유 문서 초기화

#### 수업 공유를 위한 시트
- [수요일 오전반(A)](https://docs.google.com/spreadsheets/d/1Ev2qldkWk9Ck9mifSDjd6PUdBsmqQ09GwcRYNBimAiU/edit?usp=sharing)
- [수요일 오후반(B)](https://docs.google.com/spreadsheets/d/1XRHJLVHNvmBizi7b9qTrTE_BI2of6pDotHv_g_3GVv0/edit?usp=sharing)
- [월요일 오후반(C)](https://docs.google.com/spreadsheets/d/1dVVLzMvsYvR8A1adzyzoyq8N9XTqmu-KQ3TCkBtKrbE/edit?usp=sharing)

#### 수업 설문 
- 인공지능소프트웨어과 주관 반 수강생(수요일 오전(A), 오후(B))
  - [교과목 학습효과 분석](https://forms.office.com/r/sBYCa47wf0)  
  - [플립러닝 학습효과 분석](https://forms.office.com/r/dZ0Hz3EaEt)

- 빅데이터경영과 주관 반 수강생(월요일 오후(C))
  - [교과목 학습효과 분석](https://forms.office.com/r/sBYCa47wf0)  

## W02
- 버전관리와 깃 개요
- 깃 설정과 기본 명령어
- 실습: config add commit log show
  - log: 해당 커밋(없으면 HEAD)부터 이전의 모든 커밋 표시 
  - show: 해당 커밋(없으면 HEAD), 하나의 파일 변화 등의 자세한 정보 표시
  - C반: 모듈3까지
- 저장소 생성과 add, commit 등에서 오류가 발생할 수 있는 중요한 설정
  ```bash
     $ git config --global user.name hskang
     $ git config --global user.email hskang@dongyang.ac.kr
     $ git config --global core.autocrlf true
  ```
- 저장소의 기본 브랜치 이름을 main으로 지정
  ```bash
     $ git config --global init.defaultbranch main
  ```
- 윈도 carriage return, line feed가 변환될 때 경고가 발생하지 않도록 하는 설정
  ```bash
     $ git config --global core.safecrlf false
  ```
- git bash에서의 기본 편집기 설정, notepad 또는 visual studio code
  ```bash
     $ git config --global core.editor notepad
     $ git config --global core.editor 'code --wait'
  ```
## W03
- WD와 SA 삭제 git rm
- WD와 SA 이전으로 restore
- 깃 커밋 해시(commit hash)와 헤드(head)
  - 헤드 이전을 표시하는 ~ ^
- 커밋 이력 정보 log & show
  - log –p --patch –2 --stat
- 깃허브 계정의 PAT(Personal Access Token) 생성
- 깃과 깃허브 연동 기초(깃허브 저장소 생성, clone, 깃허브 저장소 파일 생성, pull, 지역 저장소 파일 수정, push)
- 자기성찰  
- 가장 처음 push 명령 시 발생하는 대화상자  
  - ![image](https://user-images.githubusercontent.com/70050528/191659534-852629cf-b363-4b64-968f-42ac88f27955.png)

- 가장 처음 push 명령 시 암호 지정 방법
  ```bash
     $ git push -u https://{token}@github.com/{username}/{repo_name}.git
     $ git push -u https://ghp_GeU8yVKNmKdIpZ787LHDb6HARqF8h@github.com/lee7py/Python-Programming.git
  ```
- 현재 브랜치 이름을 main 수정
  ```bash
     $ git branch -M main
  ```
## W04
- 깃허브에서의 저장소 생성·삭제,  파일수정, Fork
- 깃과 깃허브를 활용한 저장소 생성과 복제(clone), 푸시(push)와 풀(pull)
- 이름만 생성한 깃허브에 저장소 push  
- 원격저장소의 이름을 생성·관리
- 플립러닝 In-class 수행
  - 5장 발표
    1. 5.3 ~ 5.4: A반(3조 박재선) B반(1조 이은준)
    2. 5.5 ~ 5.7: A반(2조 권민정) B반(2조 마인혁)
  - 실습 과제 수행
  - 팀 활동(팀원이 모두 과제를 수행하도록 협업 유도)
  - PR(Pull Request) 수업 및 수행 내용 PR로 보내기
  - 플립러닝 현황 조사

>  
> #### QC반 강의  
>  
>> - 03주 실습시트 모듈 6에서 시작
>> - 04주 문제시트 정답으로 합시다.
>> - Fork와 PR
>> - 팀 및 개인 과제  
>>    - [개인과제] 마크다운(markdown) 태그와 사용 방법 [C반 2022 10/12(수)까지]
>>    - [팀과제] 오픈소스소프트웨어 개요와 역사 [C반 2022 10/16(일)까지]
>  

## W05(2022.10.05수)
- FL 퀴즈 점검 및 성적 처리 리뷰
- [신산업사업단의 플립러닝 '학습 전 설문' 조사](https://forms.gle/d81Swkky2GRFBQ2z8)
- Forked된 깃허브 저장소에서 파일 업로드 후 끌기요청(pull request)
- 팀저장소를 Forked 한 후 팀원 저장소에서 끌기요청(pull request)과 병합 수행
- 깃 GUI 도구 소스트리(sourcetree) 기초
- 브랜치 개요
- [팀과제 발표] 오픈소스SW 개요와 역사 발표(발표일 10/5)
- [역량교과목인증제] 학생보고서 소개

## W06 branch
- 브랜치 생성과 활용
- 소스트리 활용
- 플립러닝 In-class 수행
  - 6장 발표
    1. 6.1 ~ 6.4: A반(1조 주성준) A반(3조 고영진)
    2. 6.5 ~ 5.8: B반(4조 강승희) B반(4조 최정규)
  - 실습 과제 수행
  - 팀 활동(팀원이 모두 과제를 수행하도록 협업하고 팀장에게 결과 PR)
    - 수업 수행 내용 PR로 보내기
      - [06주차 QA반 In-class 결과]
      - [06주차 QA반 In-class 결과]

- [2022-2 [6주차] A, B반 오픈소스소프트웨어 플립러닝 자기주도학습 현황](https://forms.office.com/r/h52cGJdj1E)
- [깃 단축명령어 alias 설정](https://git-scm.com/book/ko/v2/Git%EC%9D%98-%EA%B8%B0%EC%B4%88-Git-Alias)

## W07 파일 차이 비교 diff
- 실습 시트 모듈 1, 2
- 실습 시트 모듈 3, 4
- checkout, detached head
- 팀과제와 개인과제 최종 일정 확인 
- 시험 샘플과 내용

## W08 중간고사
- 배운 내용에서 출제
- 깃허브 자료가 우선

## W09 임시저장 stash
- 
-
-

## W10 FL 합병과 충돌 해결
-
-
-

## W11 FL 재배치와 로그 수정
- 재배치
  - $ git rebase main  

- 로그 수정 1: 새로운 커밋 ID로 수정
  - 최근 커밋 메시지를 설정된 편집기로 수정하는 방법
     ```
        $ git commit --amend
     ```
  - 최근 커밋 메시지를 직접 입력해 수정
     ```
        $ git commit --amend -m "an updated commit message"
     ```
  - 최근 커밋의 메시지 수정하지 않고 파일 추가 수정 커밋
     ``` 
        # Edit hello.py and main.py
        $ git add hello.py
        $ git commit 
        # Realize you forgot to add the changes from main.py 
        $ git add main.py # 잊은 파일을 더 추가 후 다시 커밋 수정
        $ git commit --amend --no-edit # 메시지 수정 없이 다시 커밋 수정
     ```  

- 작업공간이 깨끗한 이후 이전 여러 개의 커밋을 수정, 이전 커밋을 다시 작성한 경우 새 ID가 부여
  - rebase의 --interactive를 사용하여 커밋 시퀀스를 새로운 기본 커밋에 결합, HEAD~3: 수정할 커밋의 직전 커밋  
     ```
        $ git rebase -i HEAD~3
     ```
  - 명령어
    - p(ick): 해당 커밋을 수정하지 않고 그냥 사용
    - r(eword): 개별 커밋 메시지를 다시 작성   
    - s(quash): 계속된 이후 커밋을 이전 커밋에 결합(p-s 순서로)
    - d(rop): 커밋 자체를 삭제

- [merge와 rebase 유튜브 동영상](https://www.youtube.com/watch?v=TZ4IzxhjQp4)
- [Git Rebase --Interactive 옵션 알아보기](https://wormwlrm.github.io/2020/09/03/Git-rebase-with-interactive-option.html)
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

- 팀 깃허브의 한 저장소를 clone해서 user/ai7dnn(자신ID) 으로 브랜치를 만들어 파일을 ai7dnn.py 파일을 생성해 다시 깃허브에 올리기
  - $ git push origin user/ai7dnn 
