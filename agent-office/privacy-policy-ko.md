# 코지비지 개인정보처리방침

**시행일: 2026-12-26**

---

**운영자:** GoWeAre · **문의:** go.we.are.official@gmail.com

코지비지(이하 "앱")는 사용자의 컴퓨터에서만 동작하는 Windows·Mac 앱입니다. 운영자는 앱을 통해 사용자의 개인정보를 수집·전송·판매하지 않습니다.

**앱이 읽는 정보.** 사용자가 연결한 AI 코딩 도구(Claude Code·Codex·Antigravity·Gemini CLI·OpenCode·Cursor)의 로컬 세션 기록(프로젝트 이름, 작업 상태, 시각, 요청·도구 실행 기록, 사용량 등)을 읽어 화면과 알림에 표시합니다. 원본 기록은 수정하지 않으며, 앱이 AI 모델을 호출하지 않습니다. 사용자가 미리보기를 요청한 경우에만 해당 세션 작업 폴더의 파일을 읽습니다. Mac에서는 사용자가 손쉬운 사용 권한을 허용한 경우에만 창 이동·자동 배치를 위해 지원하는 IDE·터미널 창의 제목·위치·크기를 읽으며, 창 내용은 캡처하지 않습니다.

**컴퓨터에 저장하는 정보.** 연결 폴더 경로, 층 배치, 화면·알림 설정, 세션 별칭·메모, 창 연결, 사무실 꾸미기 진행 상황을 Windows는 `%LOCALAPPDATA%\AgentOffice`, Mac은 `~/Library/Application Support/AgentOffice`에 저장합니다. Mac의 화면 설정과 캐시는 macOS가 `~/Library/WebKit/com.goweare.agentoffice`와 `~/Library/Caches/com.goweare.agentoffice`에 둡니다. 이 정보는 운영자에게 전송되지 않습니다.

**외부 전송.** 앱에는 분석 도구, 광고, 계정 서버, 로그 업로드 기능이 없습니다. 화면과 수집기는 이 컴퓨터 내부(127.0.0.1)에서만 통신합니다. Windows, macOS, Microsoft Store, Steam, WebView2와 각 AI 코딩 도구 자체의 데이터 처리는 각 제공자의 정책을 따릅니다.

**선택형 저장 동기화.** Steam Cloud가 활성화되었거나 사용자가 OneDrive 같은 동기화 폴더를 선택하면, 해당 동기화 프로그램(Steam, OneDrive 등)이 공통 저장 파일을 전송합니다. 이 파일에는 사무실·펫 이름, 화면 언어·조명·테마, 직원·사용자·펫 외형, 보유 가구, 로비 배치, 배치 프리셋, 생활 진행, 앨범 이름이 포함됩니다. 세션 원본, 프로젝트 경로, 프로젝트별 층 배치, 세션 별칭·메모, 창 연결은 포함되지 않습니다. 전송과 보관은 각 제공자의 정책을 따르며, 운영자는 저장 파일을 받지 않습니다. 연결을 끄거나 컴퓨터의 데이터를 삭제해도 이미 전송된 클라우드 사본은 삭제되지 않습니다.

**삭제.** Microsoft Store 앱을 제거하면 패키지 내부의 로컬 저장소는 삭제되지만, 이전 ZIP 버전 등이 만든 `%LOCALAPPDATA%\AgentOffice` 폴더는 남을 수 있습니다. Windows의 Steam·ZIP 설치본은 앱을 완전 종료한 뒤 `%LOCALAPPDATA%\AgentOffice` 폴더를 삭제하면 앱이 만든 데이터가 지워집니다. Mac에서는 메뉴 막대에서 앱을 완전 종료한 뒤 `~/Library/Application Support/AgentOffice`, `~/Library/WebKit/com.goweare.agentoffice`, `~/Library/Caches/com.goweare.agentoffice` 폴더를 삭제하세요. 데이터 폴더가 남아 있으면 같은 사용자로 재설치했을 때 진행 상황이 유지됩니다. 원본 세션 기록은 삭제되지 않으며 각 코딩 도구에서 관리합니다.

**문의와 피드백.** 사용자가 이메일로 직접 보낸 피드백은 문의 응대 목적으로만 사용하며, 요청 시 삭제합니다. 세션 원본·API 키·전체 경로는 보내지 마세요.

**변경.** 외부 전송이 필요한 기능을 추가하는 경우 이 방침을 먼저 갱신하고 앱에서 동의를 받습니다.
