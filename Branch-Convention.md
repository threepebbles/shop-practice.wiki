## Branch type

### Permanent Branches
- `main`: 제품으로 출시될 수 있는 안정된 브랜치
- `dev`: 제품의 다음 출시 버전을 개발하는 브랜치

### Temporary Branches

`dev` 브랜치로부터 branch off되는 브랜치입니다.

- `feat`: 새로운 기능을 개발하는 브랜치
- `fix`: 버그 수정을 하는 브랜치
- `refactor`: 리팩터링하는 브랜치
- `cicd`: CI/CD 관련 작업을 하는 브랜치
- `chore`: 그 외 기타 작업을 하는 브랜치
- `hoxfix`: 긴급 수정 작업을 하는 브랜치

## Branch Naming

```
<branch-type>/<brief-description>-#<issue-number>
```

## Branch Naming Examples
- `chore/init-project-#1`
- `chore/setup-prettier-#2`
- `feat/login-api-#3`
- `fix/sign-validation-#4`
