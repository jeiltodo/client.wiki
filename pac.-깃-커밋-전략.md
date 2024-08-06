### ☑️ 새로운 feature에 대한 conflict만 해결 할 수 있도록 <br/> feature branch에서 `git pull develop`을 한 뒤에 feature branch를 develop에 push합니다.

<br/><br/><br/>

-- COMMIT END ---

## <타입> 리스트

Feat : 기능 추가

Fix : 버그 수정 및 기능 수정

Refactor: 리팩토링 (함수 분리/이름수정 등 실행 결과의 변경 없이 코드 구조를 재조정)

Style : 스타일 (코드 컨벤션 수정: 비즈니스 로직에 변경 없음)

Docs : 문서 (README 등 문서 추가/수정/삭제)

Test : 테스트 (테스트 코드 추가/수정/삭제: 비즈니스 로직에 변경 없음)

Chore : 기타 사소한 변경사항 (빌드 스크립트 수정 등)

Remove : 불필요한 파일 삭제

-----------------

제목 첫 글자를 대문자로

제목은 명령문으로

제목 끝에 마침표(.) 금지

-----------------
### Footer(선택사항)
`issue tracker ID 명시하고 싶은 경우에 작성한다.`

유형: #이슈 번호 형식으로 작성한다.

여러 개의 이슈번호는 쉼표(,)로 구분한다.

이슈 트래커 유형은 다음 중 하나를 사용한다.

|유형||
|---|---|
| Fixes | 이슈 수정중 (아직 해결되지 않은 경우)|
|Resolves | 이슈를 해결했을 때 사용 |
| Ref | 참고할 이슈가 있을 때 사용 |
| Related to | 해당 커밋에 관련된 이슈번호 (아직 해결되지 않은 경우)|

-----

### Example
```
Feat: 회원 가입 기능 구현

- SMS, 이메일 중복확인 API 개발

Resolves: #123
Ref: #456
Related to: #48, #45
Feat : Create Dropdown Menu
```