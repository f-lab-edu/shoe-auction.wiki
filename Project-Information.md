# 프로젝트 주제 : shoe-action

최근 패선엽계에서 한정판 스니커즈 리셀(resell · 재판매)이 화두로 떠오르고 있는 점을 고려하여 판매자와 구매자 사이에서 중개자 역할을 통해 가품 판매 방지와 사기 방지를 지원하는 중개 거래 플랫폼

# 사용 기술

![적용기술](https://user-images.githubusercontent.com/39195377/111874691-b4410280-89d9-11eb-80b3-aaa96dc94cfa.PNG)


## 공통 사항

#### 커밋 컨벤션 통일

✅ 기본적으로 커밋 메시지는 제목  / 본문 / 관련이슈로 구분한다.    
✅ feat : 새로운 기능 추가    
✅ fix : 버그 수정   
✅ docs : 문서 수정    
✅ style : 코드 포맷팅, 세미콜론 누락, 코브 변경이 없는 경우  
✅ refactor : 코드 리펙토링  
✅ test : 테스트코드, 리펙토링 테스트 코드 추가  
✅ chore : 기타 변경사항  
✅ 제목은 50자를 넘기지 않고, 맞침표를 붙이지 않는다.  
✅ 영어로 작성할시 과거시제를 사용하지 않고 명령어로 작성하며, 첫 글자는 대문자를 사용한다.  
✅ 선택사항 이므로 모든 커밋에 본문내용을 작성할 필요는 없다.  
✅ 본문은 "어떻게" 보다 "무엇을" 과 "왜"를 설명한다.  
✅ 한줄에 최대 72자를 넘기지 않고 제목과 구분되기 위해 한칸 띄워 작성한다.  
✅ 선택사항 이므로 모든 커밋에 꼬리말을 작성할 필요는 없다.  
✅ 이슈번호를 적는다. 여러개 적어도 상관 없다.  


#### 프로젝트 컨벤션

- PR을 통한 merge :  [리뷰어가 모두 approve 해야 merge 가능하도록 제한](https://vsh123.github.io/github/github-PR-setting/)

- [Google checkStyle](https://checkstyle.sourceforge.io/google_style.html) 적용


******************

## Git-Flow 브랜치 전략

![깃플로우](https://user-images.githubusercontent.com/39195377/111874689-b1461200-89d9-11eb-96bb-5b30d9a315ec.PNG)

✅ master : 베포 단계에 출시될 수 있는 브랜치  
✅ develop : 개발이 끝난 버전을 개발하는 브랜치  
✅ feature : 기능을 개발하는 브랜치  
✅ release : 베포 버전을 준비하는 브랜치  
✅ hotfix : 베포 버전에서 발생한 버그를 수정 하는 브랜치  
✅ issue/* : issue를 나누어서 개발에 적용하는 브랜치

**Reference** : [우아한 형제들 기술블로그 : Git-flow](https://woowabros.github.io/experience/2017/10/30/baemin-mobile-git-branch-strategy.html)