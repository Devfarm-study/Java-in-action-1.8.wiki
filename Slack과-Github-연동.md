# Slack과 Github 연동하기 (2018/10/03)
## 준비 사항
- Github와 Slack 계정 필요

## Slack에 Github 설치
### 1. 왼쪽 메뉴 탭의 Apps 메뉴를 클릭한다.

![slack_github_1.png](images/slack_github_1.png)

### 2. github를 검색한다.
- Github와 Github Notifications(Legacy)의 차이
    - Legacy의 경우 기업 대상

### 3. Github의 Install 버튼 클릭

![slack_github_2.png](images/slack_github_2.png)

### 4. Install 버튼 클릭

![slack_github_3.png](images/slack_github_3.png)

### 5. Continue 버튼 클릭

![slack_github_4.png](images/slack_github_4.png)

### 6. 기본(All Public Channels) 선택 후, Install 버튼 클릭

![slack_github_5.png](images/slack_github_5.png)

## Slack에 Git Noti 받기
### 1. 전달받고자 하는 채널에서 "/github subscribe **"를 입력
(**는 github repository 주소, Devfarm-study/Java-in-action-1.8)

### 2. 다음과 같은 알림에서 Connect GitHub account 버튼 클릭

![slack_github_6.png](images/slack_github_6.png)

### 3. 추가하고자하느 Organization 선택
![slack_github_7.png](images/slack_github_7.png)

### 4. 옵션 설정 후, 인스톨 버튼 클릭 (defalut - All repositories)

![slack_github_8.png](images/slack_github_8.PNG)

### 5. 패스워드 입력

![slack_github_9.png](images/slack_github_9.PNG)

### 6. 채널에 /github subscribe list 입력하여 정상 등록 확인 or "Subscribed #java-in-action to Devfarm-study/Java-in-action-1.8" 가 표시 됬는지 확인