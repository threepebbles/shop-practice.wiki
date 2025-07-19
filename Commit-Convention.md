## Commit Type

- `feat`: 새로운 기능 추가
- `fix`: 버그 수정
- `refactor`: 기능 변경 없이 코드 구조 개선
- `docs`: 문서 관련 작업
- `style`: 스타일 변경 (code reformat, indentation 등)
- `test`: 테스트 코드 관련 작업
- `cicd`: CI/CD 관련 작업
- `chore`: 빌드, 설정 등 자잘한 수정
- `hotfix`: 긴급 수정
  - 빠르게 사용자에게 수정된 코드를 제공하기 위해 hotfix 커밋으로 관리합니다.
  - `hotfix` 브랜치를 만들고, 개발 서버에 배포하고 PR, 코드 리뷰 과정 없이 `main` 브랜치에 직접 커밋합니다.

## Commit Format
```
<commit-type>: <title>

<body> (Optional)
```

## Example
```
feat: 사용자 로그인 기능 추가

- 이메일, 비밀번호를 통한 로그인 API 구현
- JWT Access Token 발급 로직 추가
- 비밀번호는 BCrypt로 암호화된 값 비교
- 로그인 실패 시 예외 처리 및 적절한 응답 반환
```
