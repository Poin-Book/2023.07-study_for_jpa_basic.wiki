## Commit message 작성 규칙
- Commit message를 작성시에 아래의 형태를 기본으로 한다.
  ```git
  {타입} : {내용} (#이슈 번호)
  ex) :memo: [Docs] : Note 작성 (#1)
  ```

- 타입 : commit message의 타입을 의미하며 타입의 종류는 아래와 같다.
  ```git
  :sparkles: [Feat] : 새로운 기능 추가
  :bug: [Fix] : 버그 수정
  :memo: [Docs] : 문서 수정
  :white_check_mark: [Test] : 테스트 코드 추가
  :recycle: [Refactor] : 코드 리팩토링
  :art: [Style] : 코드 의미에 영향을 주지 않는 변경사항
  :construction_worker: [Chore] : 빌드 부분 혹은 패키지 매니저 수정사항
  ```

- 이슈 번호 : commit과 관련된 이슈 번호를 이용하며 관련 이슈가 없을 경우에 생략 가능하다.

## Branch 이용 규칙
- branch는 모두 master에서 진행한다.

## Issue 이용 규칙
- 스터디 관련 Issue는 스터디 시간에 다같이 생성한다.
- Issue는 특별한 이유가 있지 않는 한 close 하지 않는다.
- 대신 Label을 통해 상태를 공유 한다.

[작성 상태 Label]
> 여기서 `작업 상태`란 문서 작성을 기본으로 질문 답변, 문제 해결 중의 모든 상황을 통틀어 이야기 한다. <br>
> ex) 문서 작성은 완료 되었지만 질문 답변이 끝나지 않았다면 `In progress` Label을 이용한다.
- To-do : 작성 시작하기 전 상태를 이야기 한다.
- In progress : 작성 중인 상태를 이야기 한다.
- Done : 작성이 완료된 상태를 이야기 한다.

[특수 Label]
> 특수 Label을 이용하기 전에 관련 글을 Issue 상에 작성 후 Label을 적용하는 것을 기본으로 한다.
- Issue : 오타, 개념 오류 등의 문제 상황이 생겼을 때 이용한다.
- Qustion : 질문 사항이 있을 때 이용한다.


## Markdown 작성 규칙
> 각 Chapter의 담당자가 해당 주제의 문서를 작성하는 것을 기본으로 한다.

- 정리 작성시에는 목차를 꼭 만든다.
  - 목차에는 자세한 내용이 들어갈 필요는 없다.
  - 레퍼런스가 있으면 레퍼런스를 모아둔 목차를 따로 만들어 관리한다.
- 그 외의 작성은 작성자의 마음대로 진행한다.