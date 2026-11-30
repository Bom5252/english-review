# 라이브 아카데미 복습 (GitHub Pages 버전)

라이브아카데미 수업 영상을 앱 안에서 보면서, 배운 표현으로 인출 연습·말하기 연습을 하는 개인용 웹앱.

## 파일
- `index.html` — 앱 전체
- `lessons.json` — 레슨 데이터 (새 수업은 여기에 추가)

## 처음 올리기 (5분)
1. github.com 에서 **New repository** → 이름 예: `english-review` → **Public** → Create.
2. 저장소 화면에서 **Add file → Upload files** → `index.html`, `lessons.json`, `README.md` 를 끌어다 놓고 **Commit changes**.
3. **Settings → Pages** → Source: **Deploy from a branch**, Branch: **main / (root)** → Save.
4. 1~2분 뒤 `https://<내 아이디>.github.io/english-review/` 로 접속.

## 새 레슨 추가
Claude에게 유튜브 링크를 보내면 `lessons.json` 새 버전을 만들어 줌 → 저장소에서 `lessons.json` 을 열고 연필 아이콘(Edit) → 전체 교체 → Commit.
(Claude에 GitHub을 연결해 두면 Claude가 직접 커밋할 수 있음.)

## 알아둘 점
- 음성 입력은 크롬/엣지에서 동작 (처음에 마이크 권한을 물어봄).
- 연습 기록과 복습 일정은 **그 브라우저에만** 저장됨. 기기를 바꾸거나 브라우저 데이터를 지우기 전에 기록 탭의 "백업 파일 받기"로 저장해 두고, 새 곳에서 "백업 불러오기".
- 주간 피드백: 기록 탭 "최근 7일 기록 복사" → Claude 채팅에 붙여넣기.
- 저장소가 Public이면 레슨 내용(문장·표현 정리)은 누구나 볼 수 있음. 연습 기록은 올라가지 않음.
