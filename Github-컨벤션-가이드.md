### 1. Commit Message Structure

```Markdown
제목 (Type: Subject)
<Space>
본문 (Body)
<Space>
꼬리말 (Footer)
```

### 2. Commit Type
|Tag Name | Description|
|-- | --|
|Feat | 새로운 기능을 추가|
|Fix | 버그 수정|
|Design | UI 디자인 변경|
|!BREAKING CHANGE | 커다란 API 변경의 경우|
|!HOTFIX | 급하게 치명적인 버그를 고쳐야하는 경우|
|Style | 코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우|
|Refactor | 프로덕션 코드 리팩토링|
|Comment | 필요한 주석 추가 및 변경|
|Docs | 문서 수정|
|Test | 테스트 코드, 리펙토링 테스트 코드 추가, Production Code(실제로 사용하는 코드) 변경 없음|
|Chore | 빌드 업무 수정, 패키지 매니저 수정, 패키지 관리자 구성 등 업데이트, Production Code 변경 없음|
|Rename | 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우|
|Remove | 파일을 삭제하는 작업만 수행한 경우|
|Config | tuist 관련 작업을 수행한 경우|

### 3. Subject
- 제목은 50글자 이내로 작성합니다.
- 첫글자는 대문자로 작성합니다.
- 마침표 및 특수 문자는 활용하지 않습니다.
- 영문으로 작성하는 경우 동사원형을 활용합니다.
- 간결하고 요점적으로 작성합니다.

### 4. Body
- 72자 이내로 작성합니다.
- 최대한 상세하게 작성합니다.
- 어떻게 변경했는지보다는 왜 변경하였는지 작성합니다.












