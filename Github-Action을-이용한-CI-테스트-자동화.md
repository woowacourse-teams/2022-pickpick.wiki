
# 개요

- 특정 이벤트가 발생했을 때 테스트를 자동화하여 원활한 CI가 가능하게 하고자 합니다
- PR 생성, PR에 추가 PUSH, MAIN 브랜치에 PUSH(MERGE) 등의 경우에 해당합니다

<br><br>

# 흐름

- `.github/workflows/파일명.yml` 파일을 추가합니다
- 해당 파일에 있는 설정에 따라 특정 이벤트에 정해진 job을 수행합니다
- 수행한 결과가 PR에 함께 표기됩니다
- 수행 도중 이슈가 발생했을 경우, detail 정보를 통해 로그를 확인할 수 있습니다.

<br><br>

# 적용한 코드

```yaml
name: 줍줍 백엔드 CI 테스트 자동화

on:
  push:
    branches:
      - main
      - release/*
      - develop
    paths: 'backend/**'
  pull_request:
    branches:
      - main
      - release/*
      - develop
    paths: 'backend/**'

defaults:
  run:
    working-directory: backend

jobs:
  build:

    runs-on: ubuntu-latest

    steps:
      - name: 리포지토리를 가져옵니다
        uses: actions/checkout@v3
        with:
          token: ${{ secrets.SUBMODULE_TOKEN }}
          submodules: recursive

      - name: JDK 11을 설치합니다
        uses: actions/setup-java@v3
        with:
          java-version: '11'
          distribution: 'temurin'

      - name: Gradle 명령 실행을 위한 권한을 부여합니다
        run: chmod +x gradlew

      - name: Gradle build를 수행합니다
        run: ./gradlew build

      - name: 테스트 결과를 PR에 코멘트로 등록합니다
        uses: EnricoMi/publish-unit-test-result-action@v1
        if: always()
        with:
          files: '**/build/test-results/test/TEST-*.xml'

      - name: 테스트 실패 시, 실패한 코드 라인에 Check 코멘트를 등록합니다
        uses: mikepenz/action-junit-report@v3
        if: always()
        with:
          report_paths: '**/build/test-results/test/TEST-*.xml'
          token: ${{ github.token }}

      - name: build 실패 시 Slack으로 알립니다
        uses: 8398a7/action-slack@v3
        with:
          status: ${{ job.status }}
          author_name: 백엔드 빌드 실패 알림
          fields: repo, message, commit, author, action, eventName, ref, workflow, job, took
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
        if: failure()
```

<br><br>

# 적용 결과

- PR 생성 시 빌드 테스트 수행중인 모습
<img src="https://user-images.githubusercontent.com/62681566/180841661-6a0f6477-1eed-479b-8ea4-9bf5c79cff6b.png" width="500px">

<br><br><br>

- Actions 메뉴에 진입하여 진행된 로그 확인하는 모습
<img src="https://user-images.githubusercontent.com/62681566/180842026-d41be80b-863f-4631-bd7d-91a79a7b467c.png" width="500px">

<br><br><br>

- 테스트 실패하여 Slack에 알림이 온 모습
<img src="https://user-images.githubusercontent.com/62681566/180842117-c4b0d0d9-eada-4658-882c-64c9cbfd11a3.png" width="300px">

<br><br><br>

- 정상 성공한 모습
<img src="https://user-images.githubusercontent.com/62681566/180842223-98e280bf-2db0-4bc2-b9e1-ab95c2403200.png" width="400px">

<br><br><br>

- Slack으로 정상 알림이 온 모습
<img src="https://user-images.githubusercontent.com/62681566/180842333-83a92e0c-18ae-44bb-b09d-edf6027c5154.png" width="300px">

<br><br><br>

# Slack 연동을 위한 웹훅 주소 설정 방법

- 알림을 받을 채널을 Slack 워크스페이스에서 생성
- https://api.slack.com 접속
- Your Apps 를 통해 설정하고자 하는 Slack App으로 진입
- 좌측 메뉴 중 Incoming Webhooks 선택
- 토클 버튼이 비활성화 되어있다면 클릭하여 활성화 처리
- Add New Webhook to Workspace 버튼을 눌러 알림 받을 채널을 설정
- 생성된 Webhook URL을 Github Repository 에 Secret으로 설정한 후, yml파일에서 이를 참조하도록 구성

<br><br><br>

# Github Repository Secret 설정 방법

<img src="https://user-images.githubusercontent.com/62681566/180843167-50f3f57c-f449-4176-b72e-920964cbe2df.png" width="500px">
<br>
<img src="https://user-images.githubusercontent.com/62681566/180843233-4b8aee46-94a1-44ac-9a79-4b414cfb2d6a.png" width="500px">
<br>
<img src="https://user-images.githubusercontent.com/62681566/180843321-4e0358df-6a03-46cf-be67-987438825bed.png" width="500px">

<br><br><br>

# 참고 자료


- [[공식 문서 링크](https://docs.github.com/en/actions)](https://docs.github.com/en/actions)
- [[yml 파일 문법 공식 문서](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions)](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions)
- [[퀵스타트 공식 문서](https://docs.github.com/en/actions/quickstart)](https://docs.github.com/en/actions/quickstart)
- [[Build & test Java with Gradle 공식 문서](https://docs.github.com/en/actions/automating-builds-and-tests/building-and-testing-java-with-gradle)](https://docs.github.com/en/actions/automating-builds-and-tests/building-and-testing-java-with-gradle)

- [2021  GPU 내껀데](https://github.com/woowacourse-teams/2021-gpu-is-mine/tree/develop/.github/workflows)
    - 하나의 yml 파일에 모든 내용을 담음
    - FE-build, FE-test, FE-storybook-build, BE-build, BE-checkstyle, BE-test 등의 작업을 수행함
- [[2021 주절주절](https://github.com/woowacourse-teams/2021-jujeol-jujeol/tree/develop/.github/workflows)](https://github.com/woowacourse-teams/2021-jujeol-jujeol/tree/develop/.github/workflows)
    - 여러개의 yml 파일에 상황별 내용을 분리함
    - admin-prod-deploy.yml, backend-prod-deploy.yml, front-prod-deploy.yml 등
    - **MVP 컨셉을 생각한다면, 주절주절이 많은 참고가 될 수 있지 않을까?**
- [[2021 다라쓰](https://github.com/woowacourse-teams/2021-darass/tree/main/.github/workflows)](https://github.com/woowacourse-teams/2021-darass/tree/main/.github/workflows)
    - 여러개의 yml 파일에 상황별 내용을 분리함
    - **BE-pr_checker.yml 파일에 빌드 결과를 Slack으로 알리는 내용이 참고될만할 듯**
- [[2021 배블](https://github.com/woowacourse-teams/2021-babble/tree/develop/.github/workflows)](https://github.com/woowacourse-teams/2021-babble/tree/develop/.github/workflows)
    - 여러개의 yml 파일에 상황별 내용을 분리함
    - **SonarQube 빌드를 사용한 점, 도커로 배포했다는 점이 참고될만할 듯**
- **[[2021 여기서 만나](https://github.com/woowacourse-teams/2021-see-you-there/tree/develop/.github/workflows)](https://github.com/woowacourse-teams/2021-see-you-there/tree/develop/.github/workflows)**
    - 프론트엔드만 Github Action 사용
    - npm install, npm run test 정도만 사용했음. 특정 브랜치 push 이벤트를 받아 처리하려 했음.
    - **정규식을 이용했다는 점, 아주 심플하다는 점에서 참고될만할 듯**