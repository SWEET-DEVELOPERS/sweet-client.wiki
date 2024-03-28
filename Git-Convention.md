### Table of Contents
[1. Commit Convention](#1-commit-convention) <br/>
[2. Issue template](#2-issue-template) <br/>
[3. PR template](#3-pr-template) <br/>
[4. Branch Management](#4-branch-management) <br/>

# 1. Commit Convention
- 기본적인것 (feat, fix, chore, ..) 중점적으로 지키기!

| 제목     | 내용                                        |
| -------- | ------------------------------------------- |
| init     | 브랜치 첫 커밋                              |
| feat     | 새로운 기능에 대한 커밋                     |
| fix      | 버그 수정에 대한 커밋                       |
| build    | 빌드 관련 파일 수정에 대한 커밋             |
| chore    | 그 외 자잘한 수정에 대한 커밋               |
| docs     | 문서 수정에 대한 커밋                       |
| style    | style: 코드 스타일 혹은 포맷 등에 관한 커밋 |
| refactor | 코드 리팩토링에 대한 커밋                   |
# 2. Issue template

# 3. PR template

# 4. Branch Management
- Git 브랜치 전략은 Git Flow를 참고하여 팀에 맞게 변경하였습니다.
    - **main**: 우리가 개발 최종시에 Merge를 하는 곳 ❗️
    - **develop** : 개발할 때 Merge
    - **hotfix** : QA 시 수정사항 반영
    - **feature**: 기능을 개발하면서 각자가 사용할 브랜치
    - **test**: 개인 연습 브랜치

```  
1. feat 브랜치를 파고 이슈 번호를 포함한 기능 단위 브랜치 생성 ex)feat/#6-login

3. develop 브랜치로 merge

4. 개발이 최종적으로 끝나면 main에 dev 브랜치 merge

5. 개발단계에서 merge가 이루어지면 develop pull 받아오기 !

````