# 팀 프로젝트 허브

화면: https://cnsfinalproject.github.io/team-hub/

화면은 읽기 전용입니다. 내용을 바꾸려면 이 레포의 `data` 폴더 JSON 파일을 고치세요.
GitHub에서 파일을 열고 연필 아이콘을 눌러 고친 뒤 **Commit changes**를 누르면, 1~2분 뒤 화면에 반영됩니다.

- JSON 문법이 틀리면 화면 위에 어느 파일이 틀렸는지 표시됩니다. 쉼표·따옴표를 확인하세요.
- 날짜는 `"2026-12-07"` 형식, 줄바꿈은 `\n`으로 씁니다.
- `id`는 파일 안에서 겹치지 않게 아무 글자나 붙입니다. 다른 항목에서 이 값으로 연결합니다 (예: 업무의 `wbsId`).
- 이 레포는 **public**입니다. 연락처·비밀번호·내부 링크처럼 공개되면 안 되는 내용은 적지 마세요.

## 파일별 항목 예시

**data/overview.json** — 프로젝트 정보 (객체 하나)
```json
{ "team": "바로바로", "project": "NOD 차용증 거래 시스템", "goal": "한 문장 목표", "start": "2026-11-23", "end": "2027-01-15", "description": "소개" }
```

**data/members.json** — 팀원 (`part`: `fe` 프론트 · `be` 백엔드 · `co` 공통)
```json
[ { "id": "m1", "name": "홍길동", "part": "be", "role": "팀장", "duty": "DB 설계" } ]
```

**data/docs.json** — 문서. 외부 링크는 `link`, 레포에 올린 파일은 `file` (파일은 `files` 폴더에 업로드)
`category`: `API 명세서` · `기능명세서` · `수행계획서` · `설계 자료` · `기타`
```json
[
  { "id": "d1", "title": "기능 명세서 v1", "category": "기능명세서", "file": "files/기능명세서.pdf", "note": "12-01 기준" },
  { "id": "d2", "title": "API 명세", "category": "API 명세서", "link": "https://example.com/api" }
]
```

**data/wbs.json** — WBS (`code`를 1, 1.1, 1.2처럼 쓰면 단계로 묶임 · `status`: `todo` `doing` `done` `hold`)
```json
[
  { "id": "w1", "code": "1", "name": "설계" },
  { "id": "w2", "code": "1.1", "name": "DB 설계", "owner": "홍길동", "start": "2026-11-24", "end": "2026-12-02", "progress": 100, "status": "done" }
]
```

**data/tasks.json** — 업무 (`status`: `todo` `doing` `review` `done` · `to`: 요청 대상 `fe`/`be`)
```json
[ { "id": "t1", "title": "로그인 응답에 닉네임 추가", "part": "be", "to": "fe", "assignee": "홍길동", "due": "2026-12-10", "status": "doing", "ref": "POST /auth/login", "wbsId": "w2", "desc": "설명" } ]
```

**data/taskComments.json** — 업무 댓글 (`at`은 생략 가능, 쓰면 밀리초 숫자)
```json
[ { "id": "c1", "taskId": "t1", "name": "홍길동", "part": "be", "text": "오늘 배포했습니다" } ]
```

**data/apis.json** — API 연동 현황 (`be` 구현 · `fe` 연동 · `test` 테스트 완료 여부)
```json
[ { "id": "a1", "method": "POST", "path": "/auth/login", "name": "로그인", "owner": "홍길동", "be": true, "fe": false, "test": false } ]
```

**data/events.json** — 일정 (`type`: `off` 휴가 · `half` 반차 · `school` 시험·수업 · `out` 외부 일정 · `etc` 기타)
```json
[ { "id": "e1", "type": "off", "member": "홍길동", "start": "2026-12-24", "end": "2026-12-26", "note": "" } ]
```

**data/meetings.json** — 회의록 (`decisions`, `actions`는 한 줄에 하나, `\n`으로 구분)
```json
[ { "id": "mt1", "date": "2026-12-07", "title": "주간 회의", "attendees": "전원", "agenda": "", "body": "", "decisions": "결정 1\n결정 2", "actions": "할 일 1" } ]
```
