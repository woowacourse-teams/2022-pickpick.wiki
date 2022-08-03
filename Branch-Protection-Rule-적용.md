<br><br>

# Branch Protection Rule

- 주요 브랜치에 대한 의도치 않은 변경을 방지하기 위함입니다
- `main`, `release*` 브랜치에 대해서 `PR -> merge` 과정을 통해서만 변경이 가능하도록 설정하였습니다

<br><br><br><br>

# 적용 방법

### 1. Settings -> Branches -> Add Protection Rule
<img src="https://user-images.githubusercontent.com/62681566/182726298-ec802b0c-a055-488a-a3cf-799f381e7f24.png" width="800px">

<br><br>

### 2. Branch 이름 작성 -> `Require a pull request before merging`, `Include administrators` 체크
<img src="https://user-images.githubusercontent.com/62681566/182726542-3c73e699-a612-4197-8032-ad662c9b1d1d.png" width="800px"><br>
<img src="https://user-images.githubusercontent.com/62681566/182726551-a59affd6-c9b9-4130-907d-b9ebfaeaffc3.png" width="400px">

<br><br>

### 3. 적용 완료된 모습
<img src="https://user-images.githubusercontent.com/62681566/182726665-7a16f09f-4fe1-4217-a8d7-db318d548ef8.png" width="800px">


<br><br><br><br>

# 적용 전

<br>

- Github 에서 main, release* 브랜치의 파일을 즉시 수정할 수 있습니다
- 로컬 개발환경에서 main, release* 브랜치에 즉시 push가 가능합니다

<img src="https://user-images.githubusercontent.com/62681566/182725796-cca5e319-e63e-46d9-906c-a8869bd5dbb9.png" width="800px">
<img src="https://user-images.githubusercontent.com/62681566/182725823-2ffdbb33-e957-40bd-a3dd-caab256dc918.png" width="800px">


<br><br><br><br>

# 적용 후

- Github 에서 main, release* 브랜치의 파일을 즉시 수정할 수 없습니다
- 로컬 개발환경에서 main, release* 브랜치에 즉시 push가 불가능합니다

<img src="https://user-images.githubusercontent.com/62681566/182727140-48ac7f9c-7bf9-4e39-b952-6d8dfac6bd9f.png" width="800px">

<br><br><br><br>

# 기타 

- `develop` 브랜치는 예외적으로 바로 수정이 필요한 경우가 있을 수 있고,
의도치 않게 수정되더라도 운영 환경에 영향이 없으므로 룰을 적용하지 않았습니다.
- `main`, `release*` 에 대해서 Check가 통과해야한다, 최소 n명의 Approval을 받아야 한다 당의 추가 규칙 적용이 가능하지만,
개발이 한창 진행중인 환경을 고려했을 때 현재 우리팀에 적용하기엔 과도하다 판단되어 보류하였습니다.
- [Github 공식문서](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/defining-the-mergeability-of-pull-requests/managing-a-branch-protection-rule)

<br><br><br><br>