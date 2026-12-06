# 팀 프로젝트 허브

화면: https://cnsfinalproject.github.io/team-hub/

오른쪽 위 **Google로 로그인**을 누르면 됩니다. 일정·업무·WBS·회의록·API 현황·댓글을 화면에서 바로 추가하고 고칠 수 있고, 누가 고치면 다른 팀원 화면에도 바로 반영됩니다.

- 데이터는 Firebase(Firestore)에 저장됩니다. 이 레포에는 화면 코드만 있습니다.
- 허용 목록에 있는 구글 계정만 볼 수 있습니다. "허용 목록에 없습니다"가 뜨면 팀장에게 이메일 추가를 요청하세요.
- 문서 파일은 구글 드라이브·GitHub 등에 올리고 그 링크를 등록합니다.

## 관리 (팀장)
- 팀원 추가·삭제: Firebase 콘솔 → Firestore Database → 규칙 탭에서 `in [...]` 안의 이메일 목록을 고치고 **게시**. (이메일은 공개 레포에 적지 않습니다. `firestore.rules`는 형식 예시입니다.)
- 카카오톡 등 앱 안 브라우저에서는 구글 로그인이 막힙니다. Chrome·Safari로 여세요.
- Firebase 설정값은 `index.html` 위쪽 `FIREBASE_CONFIG`에 있습니다. 공개돼도 되는 값이며, 접근은 규칙이 막습니다.
