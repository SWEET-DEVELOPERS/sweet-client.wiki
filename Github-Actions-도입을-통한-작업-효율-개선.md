## 0. 도입 배경
초기세팅 과정에서 CI/CD 결과를 깃헙 레포에서 확인하고 관리하여 작업 효율을 개선하고자 Github Actions를 도입하게 되었다.<br/>
Jenkins 등 다른 도구들도 있지만, 가장 간단하고 쉽기 때문에 해당 툴로 진행하였다.

## 1. 간단 소개

- 깃허브에서 제공하는 CI(Continuous Integration, 지속 통합)/CD(Continuous Deployment, 지속 배포) 플랫폼
- 빌드, 테스트, 배포 파이프라인을 자동화 할 수 있다.

### 장점

- 가독성이 높다(YAML 포맷 사용)
- 깃허브 레포에서 간단하게 CI/CD 결과 확인이 가능하다
- 이미 구현되어 있는 여러 액션 활용해서 쉽게 CI/CD 플로우 작성이 가능하다
- 커스텀 액션을 쉽게 개발 및 사용 가능하다.

### 단점

- 코드 보관 및 관리의 편리성 부족
- 아직 초기 단계라 커뮤니티 지원이 Jenkins에 비해 상대적으로 부족할 수 있다.

## 2. Workflow

- Github Actions의 최상위 개념
- 쉽게 말해, 프로젝트의 작업 흐름을 의미한다.
    - 특정 목적을 위한 실행 트리거, 환경, 기능 등 모두 포함
- YAML 파일로 작성
- 하나의 코드 저장소에 여러 workflow 파일이 존재할 수 있다
- on 속성으로 workflow 실행 시기를 정의한다.
    
    ```
    on:
      push:
        branches:
          - main
          - develop
      pull_request:
    ```
    

## 3. Job

- `jobs` : workflow 실행 시 수행할 job들을 정의한 것으로, 여러 job을 포함할 수 있다.
- 독립된 환경에서 돌아가는 하나의 처리 단위
- 각각의 job은 다른 job과 별개의 독립적인 환경에서 실행된다
- 필수 속성 : **runs-on,** **steps**
    - runs-on : Job을 실행할 환경(러너) 정의
    - steps: 실행할 Job들의 단계들을 포함하고 있다.

### 관련 PR
[[초기세팅] GitHub Actions 설정](https://github.com/SWEET-DEVELOPERS/sweet-client/pull/4)
[]()

---
### 참고자료
[deploy-pr-preview](https://github.com/marketplace/actions/deploy-pr-preview?version=v1.4.6)

[GitHub Actions를 이용한 CI/CD 구축하기](https://ji5485.github.io/post/2021-06-06/build-ci-cd-pipeline-using-github-actions/)

[PR시 미리보기 구현하기](https://usage.tistory.com/156)