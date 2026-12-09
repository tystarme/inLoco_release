# inLoco 릴리스

로컬 우선 Markdown 메모 앱 inLoco의 정식 배포 저장소입니다.

## 최신 버전 · 6.6.0

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v6.6.0/inLoco-Setup-6.6.0.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v6.6.0/inLoco-6.6.0-release.apk)

## 릴리스 기록

<!-- INLOCO_RELEASES_START -->
<!-- INLOCO_RELEASE:6.6.0:START -->
### inLoco 6.6.0

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v6.6.0/inLoco-Setup-6.6.0.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v6.6.0/inLoco-6.6.0-release.apk)

- 정렬: 폴더 · 노트 이름 차례를 Windows 탐색기와 같게 바꿨습니다 — 기호 · 숫자 → 영어 → 한글 순이고, 숫자는 크기 순(2 다음 10)입니다. 전에는 한글이 영어보다 앞에 왔습니다. 여러 노트 옮기기의 폴더 목록도 같은 차례입니다.
- 링크: 링크 위에 커서를 잠깐 올리면 주소를 말풍선으로 보여 줍니다(노트 링크는 노트 이름). 읽기 화면 · 편집 화면 · 필기 노트 어디서나 됩니다.
- PDF 내보내기: '맨 위에 파일 이름 머리글 넣기'를 끌 수 있습니다. 끄면 본문부터 시작합니다.
- PDF 내보내기: 그림 해상도를 10~100%로 고를 수 있습니다. 낮출수록 PDF가 가벼워지고, 그림이 종이에 놓이는 크기와 글자 선명도는 그대로입니다(예: 큰 사진 한 장 노트 2.1MB → 20%에서 55KB).
- PDF 내보내기의 두 선택은 다음 내보내기 때 그대로 기억합니다.
<!-- INLOCO_RELEASE:6.6.0:END -->

<!-- INLOCO_RELEASE:6.5.1:START -->
### inLoco 6.5.1

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v6.5.1/inLoco-Setup-6.5.1.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v6.5.1/inLoco-6.5.1-release.apk)

- 그림: 그림을 절대 경로(예: ![[D:\...\그림_03.png]])로 넣으면 그 파일이 vault 안에 있어도 '이미지 없음'으로 나오던 것을 고쳤습니다. 이제 vault 안 파일이면 읽기 화면 · 라이브 · PDF 내보내기 모두에서 보입니다. vault 밖 파일은 예전처럼 읽지 않습니다.
- 첨부 정리: 절대 경로로 넣은 그림도 '노트가 쓰는 그림'으로 셉니다(전에는 쓰지 않는 첨부로 볼 수 있었습니다).
<!-- INLOCO_RELEASE:6.5.1:END -->

<!-- INLOCO_RELEASE:6.5.0:START -->
### inLoco 6.5.0

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v6.5.0/inLoco-Setup-6.5.0.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v6.5.0/inLoco-6.5.0-release.apk)

- 쪽 나눔: \newpage 한 줄을 쓰면 PDF로 내보낼 때 그 자리에서 다음 쪽으로 넘어갑니다(\pagebreak도 같습니다). 화면에는 '쪽 나눔' 점선으로 보이고 종이에는 찍히지 않습니다. 필기 노트에서는 --- 쪽 --- 과 같고, LaTeX · Pandoc과 같은 뜻이라 다른 도구에서도 통합니다.
- 찾기: 다음 찾기(Enter)를 눌러도 표 한 줄의 둘째 · 셋째 칸이나 필기 노트의 다른 단으로 '지금 찾은 곳' 표시가 잘 넘어가지 않던 것을 고쳤습니다. 찾은 자리의 앞뒤 글을 견주어 정확한 곳을 칠합니다.
- 찾기: 긴 문단 안에서 찾은 곳이 칠해지기만 하고 화면 밖에 있던 것을 고쳤습니다. 이제 칠한 자리가 보이도록 스크롤합니다.
<!-- INLOCO_RELEASE:6.5.0:END -->

<!-- INLOCO_RELEASE:6.4.6:START -->
### inLoco 6.4.6

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v6.4.6/inLoco-Setup-6.4.6.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v6.4.6/inLoco-6.4.6-release.apk)

- 숫자 목록: 중간 번호를 직접 바꿔 두면(예: 1. 2. 10. 11.) 다음 Enter나 지우기 때 원래 번호로 되돌아가던 것을 고쳤습니다. 이제 직접 정한 번호는 그대로 남고, 자동 번호 매기기는 그 앞에서 멈춥니다.
- 숫자 목록: 번호 숫자를 고치면 그 아래 이어진 항목이 따라 바뀝니다(3을 10으로 바꾸면 아래가 11, 12…). 위 항목은 그대로입니다. 다시 이어지는 번호로 고치면 한 목록으로 합쳐집니다.
- 읽기 화면 · 인쇄: 목록 중간에 직접 정한 번호가 원문대로 보입니다(예전에는 첫 번호부터 이어 세어 1 · 2 · 3 · 4로 보였습니다). 모두 1.로 쓴 목록은 예전처럼 1 · 2 · 3으로 보입니다.
<!-- INLOCO_RELEASE:6.4.6:END -->

<!-- INLOCO_RELEASE:6.4.5:START -->
### inLoco 6.4.5

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v6.4.5/inLoco-Setup-6.4.5.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v6.4.5/inLoco-6.4.5-release.apk)

- 찾기: 같은 줄(같은 문단)에 찾은 글이 여럿 있을 때, 다음 찾기(Enter)를 눌러도 주황 '지금 찾은 곳' 표시가 그 줄의 첫 번째에 머물던 것을 고쳤습니다. 이제 차례대로 옮겨 갑니다(필기 노트 · 읽기 화면).
<!-- INLOCO_RELEASE:6.4.5:END -->

<!-- INLOCO_RELEASE:6.4.4:START -->
### inLoco 6.4.4

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v6.4.4/inLoco-Setup-6.4.4.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v6.4.4/inLoco-6.4.4-release.apk)

- 필기 노트 찾기: 쪽 화면에도 찾은 글을 칠하고, 지금 찾은 곳은 주황으로 표시합니다. 다음 찾기(Enter)를 누르면 읽기 · 나란히 · 편집 어느 보기에서나 쪽이 그 자리로 갑니다(전에는 칠하지 않았고, 편집 보기에서는 움직이지 않거나 엉뚱한 곳으로 갔습니다).
- 찾기에 `[^`(또는 `[^2]`)를 넣으면 화면의 각주 번호(위첨자 숫자)를 칠합니다.
- 읽기 화면 찾기에도 지금 찾은 곳을 주황으로 표시합니다.
<!-- INLOCO_RELEASE:6.4.4:END -->

<!-- INLOCO_RELEASE:6.4.3:START -->
### inLoco 6.4.3

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v6.4.3/inLoco-Setup-6.4.3.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v6.4.3/inLoco-6.4.3-release.apk)

- 필기 노트 편집: 글이 있는 글머리 항목의 글 맨 앞(점 바로 뒤)에서 한글을 칠 때, 조합 중인 글자가 보이지 않던 것을 고쳤습니다.
- 탭을 오가면 보던 자리가 맨 위나 엉뚱한 자리로 가던 것을 고쳤습니다(편집기 · 필기 노트 편집 보기 · 그리는 데 오래 걸리는 노트).
- 필기 노트: 따로 떼어 쓴 블록 수식(`$$…$$`)을 본문보다 크게(1.2배) 그립니다. 단보다 길면 본문 크기까지만 줄이고, 그래도 넘치면 `=`·`+` 뒤에서 다음 줄로 넘깁니다(쪽에 가로 스크롤 막대가 생기지 않습니다).
- 필기 노트: 본문 속 수식(`$…$`)을 본문 글자와 같은 크기로 키웠습니다(전에는 0.82배).
- 필기 노트 편집: 쪽 끝 글에서 → · ↓를 누르면 `--- 쪽 ---` 나누기 원문이 그 자리에 튀어나오던 것을 고쳤습니다. 커서는 나누기 줄을 건너 다음 쪽 글로 갑니다.
- 필기 노트 편집: 빈 줄에서 Enter를 치면 그 줄에 `\\`를 자동으로 넣어, 가운데 만든 빈 줄이 편집을 떠나도 쪽에 빈 칸 한 줄로 남습니다. 그 빈 칸에 쓰기 시작하면 `\\`는 저절로 걷히고 그 자리에 글이 들어갑니다.
- 필기 노트 편집: 글머리 항목에 커서를 두면 그 항목 밑에 빈 줄이 하나 생기던 것을 고쳤습니다.
- 필기 노트 편집: 글머리 줄 끝 오른쪽 빈 곳이나 블록 사이 틈을 누르면 단 맨 끝에 새 줄이 생기던 것을 고쳤습니다. 이제 그 높이의 줄 끝으로 커서가 갑니다.
<!-- INLOCO_RELEASE:6.4.3:END -->

<!-- INLOCO_RELEASE:6.4.0:START -->
### inLoco 6.4.0

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v6.4.0/inLoco-Setup-6.4.0.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v6.4.0/inLoco-6.4.0-release.apk)

- 인용·콜아웃 안의 접기(`> - {toggle:close} 제목`)도 접히고 펼쳐집니다. 노션에서 가져온 콜아웃 안 토글이 그대로 동작합니다(중첩 인용·인용 안 제목 접기도).
- 편집 모드의 글 모양 보기에서, 번호 목록 항목 바로 아래 붙은 콜아웃을 따로 나눕니다. 전에는 목록과 콜아웃이 이어진 절 전체가 한 덩어리라 한 곳을 고쳐도 통째로 원문으로 바뀌었습니다.
- 필기 노트 편집에서 인용·콜아웃은 쪽 모양을 그대로 두고 그 아래 상자에서 고칩니다. 전에는 인용 안을 위아래로 옮길 때 쪽이 저절로 다시 흐르며 바뀌고 쪽 밖으로 밀려나기도 했습니다.
- 필기 노트 쪽 화면의 접기 단추를 누르면 실제로 접히고 펼쳐집니다(전에는 단추만 보이고 반응이 없었고, 목록 항목의 접기는 접기로 읽히지 않았습니다).
<!-- INLOCO_RELEASE:6.4.0:END -->

<!-- INLOCO_RELEASE:6.3.5:START -->
### inLoco 6.3.5

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v6.3.5/inLoco-Setup-6.3.5.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v6.3.5/inLoco-6.3.5-release.apk)

- 필기 노트 편집에서 글머리 항목·문단 여러 개에 걸쳐 고를 수 있습니다. 누른 채 아래·위로 끌거나 Shift+↑↓로 넘어가면 같은 단 안의 블록까지 함께 열려 고른 곳이 이어집니다(Shift+Ctrl+Home/End는 그 단 끝까지). 고른 글을 지우거나 바꾸면 한 번에 됩니다. 단·쪽이 바뀌는 곳과 수식·표·그림·코드 블록 앞에서는 멈춥니다.
- 필기 노트 편집에서 Enter로 만든 빈 글머리 항목에 한글을 치면 조합 중인 글자가 보이지 않던 문제를 고쳤습니다.
<!-- INLOCO_RELEASE:6.3.5:END -->

<!-- INLOCO_RELEASE:6.3.4:START -->
### inLoco 6.3.4

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v6.3.4/inLoco-Setup-6.3.4.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v6.3.4/inLoco-6.3.4-release.apk)

- 편집기에서 스크롤바를 잡고 끌면 문서가 마우스를 못 따라가던(마우스를 끝까지 내려도 문서는 중간쯤에 머물던) 문제를 고쳤습니다. 화면 밖 내용의 높이를 미리 맞게 재 두어 스크롤하는 동안 문서 길이가 늘지 않고, 막대를 끄는 동안 마우스 움직임을 놓치지 않습니다(편집·나란히 보기 모두).
<!-- INLOCO_RELEASE:6.3.4:END -->

<!-- INLOCO_RELEASE:6.3.3:START -->
### inLoco 6.3.3

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v6.3.3/inLoco-Setup-6.3.3.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v6.3.3/inLoco-6.3.3-release.apk)

- 필기 노트 편집에서 글머리 항목 끝에 Enter를 치면 새 항목으로 넘어가는 데 0.3초쯤 걸리던 문제를 고쳤습니다(이제 거의 바로). 새 항목은 지금 고치는 블록에 이어져, 쪽 전체를 다시 그리지 않습니다.
- 필기 노트 편집에서 Enter로 만든 빈 글머리 항목에 한글이 쳐지지 않던(줄 맨 앞에 들어가 깨지던) 문제를 고쳤습니다.
<!-- INLOCO_RELEASE:6.3.3:END -->

<!-- INLOCO_RELEASE:6.3.2:START -->
### inLoco 6.3.2

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v6.3.2/inLoco-Setup-6.3.2.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v6.3.2/inLoco-6.3.2-release.apk)

- vault 밖에서 연 노트(.md·필기 노트)에 그림이 보이지 않던 문제를 고쳤습니다. 이제 그 파일이 든 폴더(와 그 아래 attachments 등)의 그림을 읽어 보여 주고, PDF로 내보낼 때도 들어갑니다. 안전을 위해 그 폴더 아래의 그림 파일만, 읽기만 합니다(20MB가 넘는 그림은 읽지 않습니다).
- 필기 노트에서 마지막 쪽 뒤로 빈 화면이 한참 더 스크롤되던 문제를 고쳤습니다(쪽을 나누려고 숨겨 둔 계산용 영역이 스크롤 길이에 들어가 있었습니다).
- 필기 노트에서 편집·나란히·읽기 모드를 바꾸면 보던 자리를 잃거나, 엉뚱한 쪽·빈 곳으로 튀던 문제를 고쳤습니다. 이제 모드를 바꿔도 보던 블록 그대로이고, 나란히 모드로 들어가면 왼쪽 편집기도 같은 자리로 갑니다.
<!-- INLOCO_RELEASE:6.3.2:END -->

<!-- INLOCO_RELEASE:6.3.0:START -->
### inLoco 6.3.0

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v6.3.0/inLoco-Setup-6.3.0.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v6.3.0/inLoco-6.3.0-release.apk)

- 필기 노트(새 파일 종류 .inote): 새 노트에서 '필기 노트'를 고르면 모눈종이 A4 쪽에 2단·노란 단 구분 띠·손글씨 글꼴(기본 푸어스토리)로 쓰는 노트를 만듭니다. 속은 마크다운이라 다른 앱에서도 글로 열립니다. 글이 차면 왼쪽 단 → 오른쪽 단 → 다음 쪽으로 저절로 넘어가고, Ctrl+Enter로 단을, Ctrl+Shift+Enter로 쪽을 직접 나눌 수 있습니다. 쪽 크기·단 수·바탕(모눈/가로줄/빈 종이)·글꼴은 노트 맨 위 정보에서 바꿉니다.
- 필기 노트 편집: 쪽 위의 글을 누르면 그 자리에서 보이는 모양 그대로(글머리 점·굵게·색·형광·제목·수식) 고칩니다. 수식·표·그림·코드는 그려진 모양 아래 상자에서 고치고, 더블클릭이나 Alt+Enter로 아무 블록이나 상자로 바꿀 수 있습니다. 빈 곳을 누르면 그 단의 마지막 글 바로 뒤에 새 문단이 생깁니다.
- 필기 노트 색 펜: Alt+1 보라 · Alt+2 빨강 · Alt+3 분홍 · Alt+4 초록 · Alt+5 노란 형광 상자 · Alt+0 기본색. 글을 고르고 누르면 그 글에 칠하고(같은 펜을 다시 누르면 풀림), 고르지 않고 누르면 이어서 치는 글이 그 색이 됩니다. 편집 툴바에도 펜 단추가 있고, 펜 색은 설정 → '필기 노트 색 펜'에서 바꿉니다.
- 필기 노트 라이브(나란히 보기): 편집기에서 커서가 있는 블록이 쪽에 표시되고, 화면 밖으로 나가면 쪽이 따라갑니다. 치는 동안에는 쪽을 멈춰 두었다가 손을 멈추면 다시 그려 입력이 끊기지 않습니다.
- 필기 노트 PDF 내보내기: 화면의 쪽 그대로 나갑니다(쪽 하나 = PDF 한 장, 노트의 쪽 크기, 모눈·색·손글씨 글꼴 포함 — 글자 검색·복사 가능).
- PDF 저장 알림에 '폴더 열기' 단추가 생겼습니다(모든 노트) — 누르면 방금 저장한 PDF를 탐색기에서 보여 줍니다.
- 폰에서 필기 노트는 단을 하나씩 세로로 보여 줍니다(왼쪽 단 → 오른쪽 단, 단 사이 노란 줄) — 화면 폭에 단 하나를 맞춰 글자가 읽기 좋은 크기가 됩니다. 쪽 나누기·파일·PDF는 그대로입니다.
- 그림 붙여넣기(Ctrl+V)가 그림 파일만 만들고 링크를 넣지 못하던 문제를 고쳤습니다(앱을 오래 켜 둔 뒤에 생김). 링크는 그 순간 화면의 편집기에 넣고, 그래도 못 넣으면 알립니다. 링크가 들어가지 못한 그림은 저장할 때 자동 정리하지 않습니다(그 때문에 붙여넣기 실패한 그림들이 한꺼번에 휴지통으로 가던 문제).
- 동기화 기록의 이름을 분명하게 바꿨습니다: '원격 삭제' → '서버에서 삭제(이 기기에서 지운 파일)', '로컬 삭제' → '이 기기에서 삭제(서버에서 지운 파일)'.
- 동기화가 '서버가 그 사이 바뀌었어요(서버 rev N) — 다음 동기화에서 다시 맞춥니다'만 되풀이하며 계속 실패하던 문제를 고쳤습니다. 다른 기기가 같은 내용을 다시 올려 서버의 판 번호만 오른 노트를 이 기기에서 지우거나 고치면, 옛 판 번호를 내밀어 매번 거부되고 있었습니다. 이제는 서버 내용이 같으면 서버의 지금 판 번호로 처리하고, 그래도 서버가 거부하면 다음 동기화에서 서버 판을 충돌 사본으로 보존한 뒤 맞춥니다(같은 실패가 되풀이되지 않습니다).
- 그림을 붙여 넣고 저장하기 전에 링크를 지우면 첨부 그림이 남던 문제를 고쳤습니다(저장할 때 휴지통으로 옮기고 '되돌리기' 알림).
- 안 쓰게 된 첨부 그림 정리: 노트에서 그림 링크를 지우고 저장하면, 그 노트 폴더의 attachments 안 그림 중 vault 어디서도 쓰지 않는 것을 휴지통으로 옮깁니다(영구 삭제 아님). 알림의 '되돌리기'로 바로 되살리고, Ctrl+Z로 링크를 되살려도 그림이 돌아옵니다. 다른 노트(저장 안 한 탭 포함)에 그 파일 이름이 있으면 남깁니다.
- 편집 모드에서 글 모양으로 보기: 커서가 있는 문단만 원문으로, 나머지는 읽기 화면과 같은 모양(서식·수식·표·그림·콜아웃)으로 보입니다. 그려진 곳을 누르면 그 자리로 커서가 가고, 체크박스는 그 자리에서 눌립니다. 설정 → '편집 모드에서 글 모양으로 보기'에서 끌 수 있습니다(라이브 나란히 보기는 그대로, 켜 두면 줄 번호는 숨습니다).
- 탭 전환이 빨라졌습니다: 최근 탭 4개의 읽기·라이브 화면을 숨겨 두었다가 돌아오면 그대로 다시 보여 줍니다(탭마다 편집·읽기 모드가 달라도). 다른 노트에 다녀와도 그림을 다시 읽지 않습니다.
- 제목 고정: 스크롤하면 지금 보는 절의 제목과 그 위 단계 제목들이 화면 맨 위에 붙어 있습니다(편집·라이브·읽기 모두). 다음 절 제목이 올라오면 자리를 내주고, 붙은 제목을 누르면 그 제목으로 갑니다. 설정 → 제목 고정에서 끌 수 있습니다.
- 라이브(나란히 보기)에서 '이 위치로 이동'이 그림·수식을 눌렀을 때 움직이지 않거나, 같은 글이 여러 번 나오는 노트에서 엉뚱한 곳으로 가던 문제를 고쳤습니다. 이제 글자·수식·그림 어디를 눌러도 그 자리(못 찾으면 적어도 그 문단)로 갑니다.
- 라이브(나란히 보기)에서 수식이 많은 노트는 글자를 칠 때마다 렌더 전체를 다시 그려 입력이 밀렸습니다. 이제 바뀐 문단만 다시 그립니다(수식 120여 개 노트에서 한 글자당 렌더 시간 약 160ms → 36ms).
- vault를 연 채로 탐색기에서 노트를 열 때 '노트를 찾지 못했습니다'가 뜨던 문제를 고쳤습니다. vault를 연 뒤에 생긴 파일(클라우드 드라이브가 받은 파일 등)은 앱의 목록에 없었습니다. 이제 목록에 없으면 vault를 다시 읽고 엽니다.
- 목록 항목 뒤 빈 줄 다음에 들여쓴 글(안쪽 항목보다 덜, 바깥 항목만큼 들여쓴 줄)이 코드 블록으로 그려지고 그 뒤 하위 항목까지 코드에 묻히던 문제를 고쳤습니다. 이제 표준 마크다운처럼 바깥 항목 안의 문단으로 그립니다.
<!-- INLOCO_RELEASE:6.3.0:END -->

<!-- INLOCO_RELEASE:6.0.6:START -->
### inLoco 6.0.6

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v6.0.6/inLoco-Setup-6.0.6.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v6.0.6/inLoco-6.0.6-release.apk)

- vault를 연 창이 있을 때 vault 밖 문서를 열면 그 창을 바꾸지 않고 새 창에 그 문서만 띄웁니다. 이미 띄운 문서를 다시 열면 그 창을 앞으로 가져옵니다.
<!-- INLOCO_RELEASE:6.0.6:END -->

<!-- INLOCO_RELEASE:6.0.5:START -->
### inLoco 6.0.5

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v6.0.5/inLoco-Setup-6.0.5.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v6.0.5/inLoco-6.0.5-release.apk)

- 폰: 라이브 화면에서 '이 위치로 이동'이 됩니다 — 길게 눌러도 메뉴가 열리고, 누른 자리로 편집기 커서가 갑니다.
- 편집·라이브·읽기 모드를 바꿀 때 보던 자리를 더 잘 지킵니다 — 커서를 두고 스크롤만 했으면 보던 화면 기준으로, 렌더가 늦게 그려져도 다시 맞춥니다. 폰은 읽기 → 편집 때 키보드를 띄우지 않습니다(탭하면 바로 편집).
- 탭을 바꿨다 돌아올 때 큰 노트도 보던 위치로 돌아갑니다.
<!-- INLOCO_RELEASE:6.0.5:END -->

<!-- INLOCO_RELEASE:6.0.4:START -->
### inLoco 6.0.4

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v6.0.4/inLoco-Setup-6.0.4.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v6.0.4/inLoco-6.0.4-release.apk)

- 표가 화면보다 넓어지면 페이지 전체가 아니라 그 표만 옆으로 넘깁니다(모든 표 — 전에는 폭을 지정한 표만).
<!-- INLOCO_RELEASE:6.0.4:END -->

<!-- INLOCO_RELEASE:6.0.3:START -->
### inLoco 6.0.3

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v6.0.3/inLoco-Setup-6.0.3.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v6.0.3/inLoco-6.0.3-release.apk)

- PC에서 vault를 여러 창으로 띄울 수 있습니다 — Vault 전환 창의 [새 창] 단추, '새 창에서 다른 폴더 열기…', Ctrl+Shift+N(빈 새 창). 점프 목록·파일 더블클릭으로 다른 vault를 열면 새 창으로 열리고, 이미 열린 vault면 그 창이 앞으로 옵니다(같은 vault는 한 창에만).
- vault를 전환하거나 새 창으로 열면 그 vault에서 열어 두었던 탭이 다시 뜹니다.
- 표 칸의 한글이 '문/서'처럼 글자마다 줄이 바뀌지 않습니다 — 띄어쓰기 단위로만 줄을 바꿉니다(화면·PDF).
<!-- INLOCO_RELEASE:6.0.3:END -->

<!-- INLOCO_RELEASE:6.0.2:START -->
### inLoco 6.0.2

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v6.0.2/inLoco-Setup-6.0.2.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v6.0.2/inLoco-6.0.2-release.apk)

- 탭을 바꿨다 돌아오면 읽기·라이브 화면이 보던 위치로 돌아갑니다(폰에서 노트를 오갈 때 맨 위로 가던 문제).
<!-- INLOCO_RELEASE:6.0.2:END -->

<!-- INLOCO_RELEASE:6.0.1:START -->
### inLoco 6.0.1

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v6.0.1/inLoco-Setup-6.0.1.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v6.0.1/inLoco-6.0.1-release.apk)

- 작업 표시줄에 고정해 둔 inLoco로 실행해도 아이콘이 하나 더 생기지 않습니다(이전 판에서 고정한 바로가기도 설치할 때 맞춥니다).
- PDF를 보면서 Ctrl+휠로 확대·축소하면 노트 글자 크기까지 같이 바뀌던 문제를 고쳤습니다.
- 들여쓴 번호 목록(1. 아래 탭으로 1. 2.)의 번호가 1·2·3·4로 이어지던 문제를 고쳤습니다.
- 목차처럼 1.1 · 1.2 · 2.1처럼 끝 점 없이 번호로 시작하는 줄이 두 줄 이상 이어지면 목록 항목처럼 줄 사이를 띄웁니다.
<!-- INLOCO_RELEASE:6.0.1:END -->

<!-- INLOCO_RELEASE:6.0.0:START -->
### inLoco 6.0.0

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v6.0.0/inLoco-Setup-6.0.0.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v6.0.0/inLoco-6.0.0-release.apk)

- inLoco를 새 바탕(Tauri)으로 다시 만들었습니다. 한글 입력과 화면 그리기가 더 매끄럽고, 설정·vault·동기화 연결은 그대로 이어받습니다.
- 라이브 프리뷰가 글자마다 바로 바뀝니다(예전엔 0.4초 늦게 바뀌었습니다).
- 엑셀 표에서 수식 칸에 수식 대신 계산값이 보입니다.
- LaTeX 문서(MiKTeX): 그림·참고문헌 파일이 빠져 있어도 나머지를 PDF로 보여 주고 무엇이 빠졌는지 알려 줍니다. `\ref`·`\cite` 번호도 제대로 나옵니다.
- PDF 내보내기의 "선택한 영역"은 편집기가 보일 때만 고를 수 있고, 몇 줄인지 함께 보입니다.
- 동기화가 판정한 뒤 이 기기에서 저장한 글은 휴지통으로 보내지 않습니다. 새 기기는 서버의 vault를 골라 이어 쓸 수 있습니다.
- 앱이 하나만 뜹니다. 파일을 더블클릭하거나 점프 목록을 눌러도 새 창 대신 떠 있는 창에서 열립니다.
- vault 밖의 .md 파일은 vault로 등록하지 않고 그 파일만 엽니다(단일 파일 모드 — [vault로 돌아가기]).
- 실행할 때 받은 노트가 목록에 없으면 "노트를 찾지 못했습니다"라고 알려 줍니다.
- 점프 목록에서 드라이브 루트(D:\ 등) vault가 열리지 않던 문제를 고쳤습니다.
- 줄이 3.1.·4.2.1.처럼 번호로 시작하면 목록 항목처럼 줄 사이를 띄웁니다(읽기·라이브·PDF).
- 노트 머리 줄에 글자 배율(%)과 읽기 본문 폭(px)이 숫자로 보입니다. 배율 숫자를 누르면 직접 고를 수 있습니다.
- PDF 내보내기에서 긴 수식·넓은 표는 쪽 폭에 맞게 줄이고, 코드 블록의 긴 줄은 다음 줄로 접습니다(예전엔 화면에서 옆으로 넘기던 부분이 PDF에서 잘렸습니다).
- Windows 시작 시 자동 실행은 설치 마법사 대신 설정에서 켜고 끕니다(이전 판에서 켜 두었다면 그대로 이어집니다).
- 업데이트한 뒤 처음 한 번은 동기화 로그인을 다시 해 주세요(이메일은 채워져 있습니다).
- 로컬 전용 vault의 휴지통에 있던 항목도 새 판 휴지통에서 그대로 보이고 되살릴 수 있습니다.
- 폰: 업데이트한 뒤 처음 실행하면 [vault 선택]을 눌러 '모든 파일 접근'을 허용하고 쓰던 폴더를 한 번 다시 골라 주세요. 고정·마지막 노트·동기화 연결은 그대로 이어집니다.
- 폰: PDF 내보내기는 기기 인쇄 창으로 열립니다. 'PDF로 저장'을 고르면 파일로 저장됩니다.
<!-- INLOCO_RELEASE:6.0.0:END -->

<!-- INLOCO_RELEASE:5.6.3:START -->
### inLoco 5.6.3

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v5.6.3/inLoco-Setup-5.6.3.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v5.6.3/inLoco-5.6.3-release.apk)

- PDF 내보내기가 읽기 화면과 같게 백슬래시 이스케이프를 따릅니다. `A\~B\~`는 PDF에도 `A~B~`로 나오고(예전엔 `\`가 같이 찍혔습니다), `\*별표\*`·`\$달러`처럼 문법 기호 앞에 `\`를 붙인 글자도 기호만 나옵니다.
- 물결 하나 취소선 `~본문~`도 PDF에서 취소선으로 나옵니다(읽기 화면과 동일). `10~20`처럼 짝이 없거나 공백으로 떨어진 물결은 글자 그대로입니다.
<!-- INLOCO_RELEASE:5.6.3:END -->

<!-- INLOCO_RELEASE:5.6.2:START -->
### inLoco 5.6.2

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v5.6.2/inLoco-Setup-5.6.2.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v5.6.2/inLoco-5.6.2-release.apk)

- 코드·편집기 글자의 한글이 번들한 Pretendard(고딕)로 나옵니다. 예전엔 기기에 따라 시스템 고정폭 글꼴(굴림체 등)로 보이는 곳이 있었습니다(폰 편집기·동기화 기록·문법 도움말 예시).
- 들여쓴 불릿(`  - 항목`) 바로 밑 숫자 목록 줄 끝에서 Enter를 치면 다음 번호(`2.`)가 붙지 않고 빈 줄만 생기던 문제를 고쳤습니다.
<!-- INLOCO_RELEASE:5.6.2:END -->

<!-- INLOCO_RELEASE:5.6.1:START -->
### inLoco 5.6.1

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v5.6.1/inLoco-Setup-5.6.1.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v5.6.1/inLoco-5.6.1-release.apk)

- 다른 문서를 만들거나 오갔다가 돌아왔을 때, 탭에 남아 있던 예전 편집 내용이 최신 저장본을 덮어쓰던 문제를 고쳤습니다. 이제 탭을 떠날 때와 파일이 같을 때만 저장 안 된 편집을 되살리고, 그 사이 파일이 바뀌었으면 어느 쪽을 열지 묻습니다(기본은 최신 저장본).
- 새 노트 만들기·닫은 탭 되살리기(Ctrl+Shift+T)로 넘어갈 때도 지금 탭의 편집 내용을 제대로 기억합니다. 예전엔 저장 안 된 편집이 여기서 사라질 수 있었습니다.
- 문서 첫 줄 맨 앞(# 제목·- 목록 앞)에서 Enter가 안 쳐지던 문제를 고쳤습니다. 같은 자리의 Ctrl+Q(인용구)·들여쓰기도 고쳤습니다.
- Shift+Enter, 글자를 선택한 채 Enter가 아무 일도 안 하던 문제를 고쳤습니다(PC). 이제 줄만 바꿉니다. 목록 이어주기 계산이 실패해도 Enter는 항상 줄을 바꿉니다.
<!-- INLOCO_RELEASE:5.6.1:END -->

<!-- INLOCO_RELEASE:5.6.0:START -->
### inLoco 5.6.0

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v5.6.0/inLoco-Setup-5.6.0.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v5.6.0/inLoco-5.6.0-release.apk)

- 동기화 알림 팝업이 사라졌습니다. 대신 상단의 새로고침 버튼이 동기화 중에는 화살표가 돌고, 끝나면 그 옆에 ✓ 업 2 · 다운 1 같은 작은 배지가 잠깐 보입니다(실패는 !, 마우스를 올리면 사유). 무엇이 올라가고 내려왔는지는 설정의 동기화 상태·로그에서 봅니다.
- 알림바가 화면 전체 폭으로 뜨지 않고 최대 480px로 뜹니다.
- 폰에서 1. 목록 줄 끝에서 Enter를 쳐도 2.가 안 붙던 문제를 고쳤습니다. 한글 마지막 글자가 아직 조합 중일 때 Enter가 오면 목록 이어주기가 빠졌습니다(백스페이스 뒤에는 되던 이유). 이제 조합 중이든 소프트 키보드든 이어집니다.
- 파일 선택 모드에서 체크한 파일들을 폴더로 끌어다 놓아도 한 번에 옮겨집니다(선택 모드에서 폴더와 루트가 드롭 대상이 됩니다). 폰은 기존 이동 버튼을 씁니다.
- PDF 내보내기 줄간격을 0.8배까지 줄일 수 있습니다(기본 1.0).
<!-- INLOCO_RELEASE:5.6.0:END -->

<!-- INLOCO_RELEASE:5.5.1:START -->
### inLoco 5.5.1

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v5.5.1/inLoco-Setup-5.5.1.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v5.5.1/inLoco-5.5.1-release.apk)

- 폰에서 탭이 여러 개일 때 탭 줄을 손가락으로 넘기면 스크롤됩니다. 예전에는 스와이프가 탭 순서 바꾸기로 먹혀 다른 탭으로 갈 수 없었습니다. 순서를 바꾸려면 탭을 길게 누른 뒤 끕니다(마우스는 그대로 바로 끌기).
- 동기화가 훨씬 자주 돕니다. 저장 뒤 잠시 후, 앱을 내리거나(폰 홈 버튼·창 최소화) 돌아올 때, 프로그램을 종료할 때, 새로고침 버튼을 누를 때 자동으로 동기화합니다. 예전에는 앱 시작 때 한 번뿐이었습니다.
- 설정의 "저장 시 자동 업로드"가 "자동 동기화"로 바뀌고 기본으로 켜집니다. 직접 꺼 두었던 분은 그대로 꺼져 있습니다.
- 종료할 때 바뀐 내용이 있으면 올리고 나갑니다(최대 10초, 건너뛰기 가능). 동기화가 겹치면 버리지 않고 끝난 뒤 한 번 더 돕니다.
- 파일 선택 모드에 이동 버튼이 생겼습니다. 여러 노트를 고르고 폴더를 선택하면 한 번에 옮깁니다. 폰에서도 이동할 수 있습니다. 일부가 실패하면 어떤 파일이 왜 안 옮겨졌는지 보여 줍니다.
- 드래그로 옮긴 노트가 열려 있으면 탭이 새 위치를 따라갑니다(예전엔 옮긴 탭이 미저장으로 남았습니다).
<!-- INLOCO_RELEASE:5.5.1:END -->

<!-- INLOCO_RELEASE:5.4.2:START -->
### inLoco 5.4.2

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v5.4.2/inLoco-Setup-5.4.2.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v5.4.2/inLoco-5.4.2-release.apk)

- 그림 문법을 ![[파일]]로 통일했습니다. Ctrl+V와 첨부 버튼이 이 문법으로 넣고, 예전 ![설명](경로)도 그대로 읽습니다.
- 그림 바로 뒤 {…}로 폭·정렬·이름표를 지정합니다. 예: ![[그림.png]]{tag=회로도, width=0.5fr, align=left}. width는 px·mm 또는 fr(본문 폭 비율), align은 left·center·right이며 기본은 가운데 정렬입니다.
- 이름표는 세 가지 중 편한 대로 씁니다: {tag=이름}, {머릿글: 이름}, 또는 그냥 {이름}. 참조는 \cite{이름}.
- 수식에도 이름표를 붙입니다. $수식${equation: eq1} 또는 $$수식$${equation: eq2}처럼 닫는 기호 바로 뒤에 적습니다.
- \cite{figure: 회로도}처럼 쓰면 이름표 글자 그대로 보이는 링크가 되고, 누르면 그 그림·수식으로 이동합니다. PDF에서도 문서 안 링크로 동작합니다.
- PDF 내보내기에 그림이 들어갑니다. 정렬·폭·이름표가 화면과 같게 나갑니다. 예전에는 PDF에 그림이 아예 빠졌습니다.
- 문법 도움말에 그림 첨부, 크기·정렬·이름표, \cite 항목을 추가했습니다.
- PDF 내보내기 글자가 갑자기 작아지던 문제를 고쳤습니다. 앱을 올려도 예전 인쇄 스타일이 남아 큰 그림이 종이를 넘치면 문서 전체가 줄어들었습니다. 이제 인쇄 스타일을 매번 새로 씁니다.
- PDF 안에서 \cite 링크를 누르면 목표보다 위 여백만큼 어긋난 곳으로 가던 것을 바로잡았습니다.
<!-- INLOCO_RELEASE:5.4.2:END -->

<!-- INLOCO_RELEASE:5.2.1:START -->
### inLoco 5.2.1

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v5.2.1/inLoco-Setup-5.2.1.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v5.2.1/inLoco-5.2.1-release.apk)

- PDF를 보다가 다른 탭에 갔다 돌아와도 보던 페이지와 배율이 그대로 유지됩니다.
- Windows에서 Alt+Tab으로 다른 앱에 갔다 돌아오면 편집기 커서가 사라져 다시 클릭해야 하던 문제를 고쳤습니다. 편집 중이었으면 편집기로, 목록을 보고 있었으면 목록으로 포커스가 돌아갑니다.
- 모바일에서 목록으로 나갔다가 열어 둔 메모로 바로 돌아가는 띠를 목록 위에 추가했습니다. 메모는 닫히지 않고 탭에 남습니다.
- 모바일 파일 목록을 타일(카드) 형태로 볼 수 있습니다. 목록 헤더의 타일 버튼으로 전환하며 설정이 기억됩니다.
- 알림바를 누르기만 해도 바로 닫힙니다. 모든 알림바 모양을 하나로 통일했습니다.
<!-- INLOCO_RELEASE:5.2.1:END -->

<!-- INLOCO_RELEASE:5.0.0:START -->
### inLoco 5.0.0

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v5.0.0/inLoco-Setup-5.0.0.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v5.0.0/inLoco-5.0.0-release.apk)

- 노트 링크([[메모]])를 눌러도 이동하지 않던 문제를 수정했습니다. 파일 이름에 한글이 들어가면 링크가 통째로 동작하지 않았습니다.
- 같은 파일 이름이 여러 폴더에 있을 때, 링크가 적힌 노트와 같은 폴더의 파일을 먼저 엽니다.
- 메모를 띄운 화면에서 제목을 눌러 바로 이름을 바꿀 수 있습니다. PDF·이미지·표 뷰어에서도 됩니다.
- 왼쪽 파일 목록에 현재 열린 메모의 위치까지 한 번에 펼치는 버튼을 추가했습니다.
- 이름을 바꾼 뒤 저장되지 않은 탭 정보가 옛 경로에 남아 앱이 닫히지 않던 문제를 함께 고쳤습니다.
<!-- INLOCO_RELEASE:5.0.0:END -->

<!-- INLOCO_RELEASE:4.27.2:START -->
### inLoco 4.27.2

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.27.2/inLoco-Setup-4.27.2.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.27.2/inLoco-4.27.2-release.apk)

- .tex 스플릿 라이브 프리뷰에서 cite 계열 인용과 ref·eqref 참조를 읽을 수 있게 표시합니다.
- quote·quotation·abstract·description과 정리·정의·증명 등 자주 쓰는 문서 환경을 빠르게 렌더링합니다.
- table·tabular·tabularx·longtable, figure·includegraphics·caption과 여러 줄 수식 환경 지원을 넓혔습니다.
- 각주·외부 링크·URL·참고문헌·verbatim·lstlisting 등 보편적인 LaTeX 문법을 스플릿 화면에서 바로 확인할 수 있습니다.
<!-- INLOCO_RELEASE:4.27.2:END -->

<!-- INLOCO_RELEASE:4.27.1:START -->
### inLoco 4.27.1

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.27.1/inLoco-Setup-4.27.1.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.27.1/inLoco-4.27.1-release.apk)

- .tex 스플릿 라이브 프리뷰를 빠른 inLoco 렌더러로 바꿔 입력할 때마다 MiKTeX PDF를 다시 컴파일하던 지연을 제거했습니다.
- 실제 LaTeX 읽기 화면에 세로·가로 스크롤바를 추가하고, 우클릭 → 이 위치로 편집기 이동을 현재 PDF 뷰어 API에 맞게 복구했습니다.
- 문서에 hyperref가 없어도 컴파일 사본에만 적용해 cite와 ref 내부 링크를 누르면 해당 위치로 이동합니다. 원본 .tex는 변경하지 않습니다.
- PDF 내보내기 줄간격은 초기 출력보다 20% 넓힌 현재 크기를 설정창의 1.0배로 재기준화했습니다. 기존 저장 기본값도 1.0배로 마이그레이션됩니다.
<!-- INLOCO_RELEASE:4.27.1:END -->

<!-- INLOCO_RELEASE:4.27.0:START -->
### inLoco 4.27.0

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.27.0/inLoco-Setup-4.27.0.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.27.0/inLoco-4.27.0-release.apk)

- Windows에 MiKTeX가 설치되어 있으면 .tex 파일을 XeLaTeX로 실제 조판해 읽기·라이브 화면에 표시합니다.
- 참고문헌이 필요한 문서는 MiKTeX의 Biber를 함께 실행하며, PDF 내보내기도 화면과 같은 컴파일 결과를 저장합니다.
- PDF에서 우클릭한 뒤 '이 위치로 편집기 이동'을 선택하면 SyncTeX 좌표를 이용해 대응하는 원문 행으로 이동합니다.
- MiKTeX가 없거나 컴파일에 실패하면 원문을 보존한 채 내장 렌더러로 전환합니다. inLoco는 TeX 엔진이나 패키지를 포함·다운로드하지 않습니다.
<!-- INLOCO_RELEASE:4.27.0:END -->

<!-- INLOCO_RELEASE:4.26.1:START -->
### inLoco 4.26.1

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.26.1/inLoco-Setup-4.26.1.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.26.1/inLoco-4.26.1-release.apk)

- .tex 파일에서 quotation과 quote 인용 환경을 실제 인용 블록으로 렌더링합니다.
- .tex 라이브 프리뷰의 우클릭 메뉴에서 ‘이 위치로 이동’을 다시 사용할 수 있으며, LaTeX 명령을 제외한 본문 기준으로 원문 위치를 찾습니다.
- 표 도움말에 왼쪽(:--- 또는 ---), 가운데(:---:), 오른쪽(---:) 정렬 예제를 명확히 추가했습니다.
<!-- INLOCO_RELEASE:4.26.1:END -->

<!-- INLOCO_RELEASE:4.26.0:START -->
### inLoco 4.26.0

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.26.0/inLoco-Setup-4.26.0.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.26.0/inLoco-4.26.0-release.apk)

- .tex 파일의 preamble은 숨기고 section, 문단, 강조, 목록, 수식, align, 기본 tabular를 실제 읽기 형태로 렌더링합니다.
- 읽기·라이브 프리뷰·PDF 내보내기가 같은 LaTeX 변환 결과를 사용하며, 편집 원문은 그대로 보존합니다.
- 지원하지 않는 input/include, TikZ 및 잘못 닫힌 문법은 빈 화면 대신 위치 안내와 LaTeX 원문으로 표시합니다.
- 검색 가능한 문법 도움말에 .tex 전체 문서 지원 범위와 제한사항을 추가했습니다.
<!-- INLOCO_RELEASE:4.26.0:END -->

<!-- INLOCO_RELEASE:4.25.0:START -->
### inLoco 4.25.0

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.25.0/inLoco-Setup-4.25.0.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.25.0/inLoco-4.25.0-release.apk)

- 도움말을 검색 가능한 문법 안내로 전면 개편했습니다. 제목, title, 표 너비, toggle, LaTeX 같은 단어로 필요한 문법을 바로 찾을 수 있습니다.
- 각 도움말에 바로 붙여 넣어 쓸 수 있는 원문 예제, 렌더 결과 설명, 주의사항과 복사 버튼을 제공합니다.
- 데스크톱에서는 넓은 도움말 창으로, 좁은 화면에서는 거의 전체 화면을 쓰는 시트로 표시합니다.
<!-- INLOCO_RELEASE:4.25.0:END -->

<!-- INLOCO_RELEASE:4.24.0:START -->
### inLoco 4.24.0

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.24.0/inLoco-Setup-4.24.0.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.24.0/inLoco-4.24.0-release.apk)

- PDF 내보내기 창에서 글자 크기를 50~200%, 줄간격을 1.0~2.0배로 조절할 수 있습니다.
- 마지막으로 선택한 PDF 글자 크기와 줄간격을 기억해 다음 내보내기에도 그대로 적용합니다.
- 글자 크기를 바꿔도 표의 px·mm·fr 열 너비와 페이지 여백은 유지됩니다.
<!-- INLOCO_RELEASE:4.24.0:END -->

<!-- INLOCO_RELEASE:4.23.2:START -->
### inLoco 4.23.2

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.23.2/inLoco-Setup-4.23.2.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.23.2/inLoco-4.23.2-release.apk)

- 읽기·스플릿 화면의 숫자 목록에서 `20.`처럼 두 자리 이상인 번호의 마침표가 다음 줄로 떨어지던 문제를 수정했습니다. 세 자리 이상의 번호도 번호와 마침표를 한 줄에 유지합니다.
<!-- INLOCO_RELEASE:4.23.2:END -->

<!-- INLOCO_RELEASE:4.23.1:START -->
### inLoco 4.23.1

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.23.1/inLoco-Setup-4.23.1.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.23.1/inLoco-4.23.1-release.apk)

- **PDF 내보내기가 화면과 같은 방식으로 그려집니다.** 지금까지는 화면과 종이를 서로 다른 방법으로 그려서 글꼴·수식·표가 계속 어긋났습니다. 이제 읽기 화면과 같은 것을 그대로 인쇄합니다.
- **수식이 이미지가 아니라 글자로 나갑니다.** KaTeX로 그려서 PDF에서 선택·검색·복사가 되고, 예전에 지원하지 못해 원문이 그대로 찍히던 `\underbrace`·`\sum` 같은 문법도 제대로 나옵니다. 내보내기 속도도 빨라졌습니다(수식을 하나씩 이미지로 굽던 단계가 없어졌습니다).
- **인터넷 없이도 PDF가 제대로 나옵니다.** 글꼴을 앱에 넣어 두었습니다. 예전에는 내보낼 때마다 글꼴을 내려받아야 했고, 연결이 없으면 한글이 통째로 빠진 PDF가 조용히 만들어졌습니다(오류 안내도 뜨지 않았습니다).
- **어느 기기에서 뽑아도 같은 결과가 나옵니다.** PC와 휴대폰이 서로 다른 시스템 글꼴을 쓰지 않도록 앱이 가진 글꼴만 사용합니다.
- 문서 안의 **링크가 PDF에서 눌립니다.**
- 본문 **줄 간격을 넓혔습니다**(1.2배). 화면보다 종이에서 답답했습니다.
- 문서 맨 위 파일 이름을 머리말처럼 작게 두어 노트 제목과 겹쳐 보이지 않습니다.
- PDF 뷰어 탭에 파일 이름이 제대로 표시됩니다.
<!-- INLOCO_RELEASE:4.23.1:END -->

<!-- INLOCO_RELEASE:4.22.0:START -->
### inLoco 4.22.0

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.22.0/inLoco-Setup-4.22.0.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.22.0/inLoco-4.22.0-release.apk)

- **PDF의 `코드`가 화면과 같은 글꼴로 나갑니다.** 앱에 들어 있는 JetBrains Mono를 종이에도 그대로 씁니다. 예전에는 내장 Courier를 썼는데 이 글꼴은 라틴 문자만 담고 있었습니다.
- **코드 안 한글이 사라지던 문제**를 고쳤습니다. 코드 글꼴이 못 그리는 글자를 이어받을 순서에 한글 글꼴이 하나도 없어서, `코드 조각` 같은 한글이 종이에서 통째로 빠졌습니다.
- **표 칸 안의 서식이 살아납니다.** `코드`·**굵게**·색·수식이 표에서만 평문으로 나오던 문제를 고쳤습니다.
- 코드 블록도 고정폭 글꼴로 나갑니다(예전에는 본문 글꼴이라 종이에서만 자간이 어긋났습니다).
- 인라인 코드의 글자색과 바탕색을 화면과 맞췄습니다.
<!-- INLOCO_RELEASE:4.22.0:END -->

<!-- INLOCO_RELEASE:4.21.1:START -->
### inLoco 4.21.1

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.21.1/inLoco-Setup-4.21.1.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.21.1/inLoco-4.21.1-release.apk)

- **로컬 전용 vault에 `.`으로 시작하는 파일이 쌓이던 문제**를 고쳤습니다. 저장할 때 만드는 임시 파일 이름이 `.`으로 시작해, 탐색기와 클라우드 동기화 클라이언트에는 보이면서 정작 앱은 숨김으로 걸러 치우지 못했습니다. 이름에서 `.`을 떼고, 저장이 실패해도 반드시 지웁니다.
- **로컬 전용 vault인데 `.sync-trash` 폴더가 생기던 문제**를 고쳤습니다. 앱을 켜거나 vault를 바꾼 직후의 첫 정리 작업이 로컬 전용 설정보다 먼저 돌아, 서버용 휴지통을 vault 안에 만들었습니다. 탐색기에서 `.md` 파일을 열 때마다 반복됐습니다.
- 이미 쌓여 있던 임시 파일은 목록을 훑을 때 함께 치웁니다(10분 넘은 것만 — 다른 창이 쓰는 중일 수 있습니다).
- vault 밖 파일을 저장할 때도 실패하면 임시 파일을 남기지 않습니다.
<!-- INLOCO_RELEASE:4.21.1:END -->

<!-- INLOCO_RELEASE:4.21.0:START -->
### inLoco 4.21.0

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.21.0/inLoco-Setup-4.21.0.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.21.0/inLoco-4.21.0-release.apk)

- **PDF 수식이 한 줄 안에서 위아래로 제멋대로 뜨던 문제**를 고쳤습니다. 문장 속 수식을 본문보다 제 깊이의 두 배만큼 띄워 놓고 있었고, 그 양이 수식마다 달라 들쭉날쭉했습니다. 이제 본문 글자와 같은 줄에 정확히 앉습니다.
- **분수가 한 줄을 통째로 차지하던 문제**를 고쳤습니다. 분수 하나가 본문 폭 전체를 먹어 문장이 끊기고 수식 사이가 벌어졌습니다.
- `\bar`·`\overline`의 **윗줄을 글자에 제대로 붙였습니다.** 글꼴의 실제 치수를 재서 글자 잉크 바로 위에 긋습니다(예전에는 글자 상자 꼭대기에 그려 한참 떠 있었습니다).
- 제곱근 기호와 늘어나는 괄호 `( ) [ ] { }`를 **직접 그립니다.** 글리프를 억지로 키우던 방식이라 수식 위아래에 빈 공간이 생기고 획 굵기가 덮개선과 어긋났습니다.
- **수식 문법을 더 알아봅니다.** `\hat` `\vec` `\tilde` `\dot` 같은 악센트, `\mathbf` `\mathbb` `\boldsymbol` 같은 서체 명령, `\displaystyle` 류 스위치, `\textbf` `\mbox`를 지원합니다. 조판에 실패한 수식만 이미지로 물러나므로, 한 문서 안에서 어떤 수식은 글자·어떤 수식은 이미지로 갈리는 일이 줄었습니다.
- `10^{-4}`의 앞선 `-`를 이항 연산자가 아닌 **부호**로 봅니다. 연산자 좌우 여백도 TeX 기준에 맞춰 좁혔습니다(`1 - p`가 두 배로 벌어져 있었습니다).
<!-- INLOCO_RELEASE:4.21.0:END -->

<!-- INLOCO_RELEASE:4.20.2:START -->
### inLoco 4.20.2

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.20.2/inLoco-Setup-4.20.2.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.20.2/inLoco-4.20.2-release.apk)

- **문장 속 수식이 조판되지 않던 문제를 고쳤습니다.** 문단·목록·제목이 수식 설정을 못 받아 문장 안의 `$…$`만 옛 근사 표기로 떨어졌습니다. 이제 블록 수식과 똑같이 조판됩니다.
- `aligned` 여러 줄 수식에 **있지도 않은 중괄호 `{`가 그려지던 문제**를 고쳤습니다. 중괄호는 `cases`에만 붙습니다.
- `\bar`·`\overline`·제곱근의 **윗줄이 글자에서 너무 멀리 떠 있던 것**을 글자에 붙였습니다.
- 인터넷이 없어 글꼴을 받지 못해도 수식을 조판합니다(내장 글꼴로 물러납니다). 예전에는 이 경우 수식이 통째로 근사 표기로 나갔습니다.
<!-- INLOCO_RELEASE:4.20.2:END -->

<!-- INLOCO_RELEASE:4.18.2:START -->
### inLoco 4.18.2

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.18.2/inLoco-Setup-4.18.2.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.18.2/inLoco-4.18.2-release.apk)

- 4.18.1과 **기능은 같습니다.** 같은 `4.18.1` 버전으로 내용이 다른 설치 파일이 두 번 만들어져, 어느 것을 설치했는지 구분할 수 없는 문제가 있었습니다. 구분을 위해 번호만 올린 판입니다.
- `4.18.1`을 설치하셨다면 이 판으로 다시 설치해 주세요.
<!-- INLOCO_RELEASE:4.18.2:END -->

<!-- INLOCO_RELEASE:4.18.1:START -->
### inLoco 4.18.1

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.18.1/inLoco-Setup-4.18.1.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.18.1/inLoco-4.18.1-release.apk)

- **Ctrl+Z로 되돌릴 수 있는 횟수가 줄어들던 문제를 고쳤습니다.** 렌더에서 시작한 편집(체크박스·토글·표)과 편집기 입력이 각각 다른 실행취소 기록에 쌓여, 한쪽을 되돌리면 다른 쪽 기록이 통째로 사라졌습니다. 이제 편집기가 있으면 편집기 기록 하나만 씁니다.
- **접기 경계에 등급이 생겼습니다.** `## ---`처럼 적으면 그 등급 **이하**의 접기만 끊습니다. `## ---`은 `##` 접기만 끊고 바깥 `#` 접기는 그대로 통과합니다. 등급이 셀수록 선이 두껍게 그려집니다.
- 등급이 없던 `---` 두 줄 형태는 없앴습니다(안쪽 구역용 경계가 바깥 접기까지 잘랐습니다). 이제 접기 경계는 `# ---` 계열 한 가지입니다.
<!-- INLOCO_RELEASE:4.18.1:END -->

<!-- INLOCO_RELEASE:4.18.0:START -->
### inLoco 4.18.0

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.18.0/inLoco-Setup-4.18.0.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.18.0/inLoco-4.18.0-release.apk)

- **접기 경계**가 생겼습니다. `---`를 두 줄 연속으로 적으면 제목 접기가 거기서 멈춥니다. `# 제목` 하나가 문서 끝까지 삼키는 걸 막을 수 있습니다.
- 접기 경계는 화면·PDF 모두 일반 구분선보다 **굵은 선**으로 그려 한눈에 구분됩니다.
<!-- INLOCO_RELEASE:4.18.0:END -->

<!-- INLOCO_RELEASE:4.17.1:START -->
### inLoco 4.17.1

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.17.1/inLoco-Setup-4.17.1.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.17.1/inLoco-4.17.1-release.apk)

- **체크박스가 사라지던 문제를 고쳤습니다.** 목록 항목 사이에 빈 줄이 하나라도 있으면 그 목록 전체의 체크박스가 그냥 불릿으로 보였습니다.
- **엉뚱한 체크박스가 체크되던 문제를 고쳤습니다.** 중첩된 항목은 렌더러가 자식부터 만들기 때문에 화면 순서와 어긋났고, 접어 둔 토글이 가린 체크박스도 순번을 밀고 있었습니다.
- 체크박스와 토글은 이제 **자동 저장하지 않습니다.** 읽으면서 접었다 폈다 할 때마다 저장·업로드가 돌아 화면이 끊겼습니다. 저장은 Ctrl+S(저장 버튼)에서만 합니다.
<!-- INLOCO_RELEASE:4.17.1:END -->

<!-- INLOCO_RELEASE:4.17.0:START -->
### inLoco 4.17.0

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.17.0/inLoco-Setup-4.17.0.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.17.0/inLoco-4.17.0-release.apk)

- **체크박스를 눌러도 파일이 바뀌지 않던 문제를 고쳤습니다.** 편집기 본문과 어긋나 옛 내용이 덮어쓰던 것이 원인이었습니다. 체크 한 번을 Ctrl+Z로 되돌릴 수도 있습니다.
- 토글 문법이 줄 **맨 앞**으로 왔습니다: `## {toggle} 제목`, `- {toggle} 항목`. 접기 버튼도 줄 앞(목록에서는 bullet 옆)에 그려집니다.
- `{toggle:close}` / `{toggle:open}`으로 처음 상태를 정할 수 있고, **버튼을 누르면 원문이 그대로 바뀝니다.** 접어 둔 상태가 파일에 남아 재시작·동기화·다른 기기에서도 유지됩니다.
- 예전 문서의 줄 끝 `{toggle}` 표기도 그대로 동작합니다. 원문을 임의로 옮기지 않습니다.
- PDF에 `{toggle}` 글자가 본문으로 인쇄되던 문제를 고쳤습니다. 접어 둔 내용도 종이에는 모두 펼쳐서 나옵니다.
<!-- INLOCO_RELEASE:4.17.0:END -->

<!-- INLOCO_RELEASE:4.16.0:START -->
### inLoco 4.16.0

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.16.0/inLoco-Setup-4.16.0.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.16.0/inLoco-4.16.0-release.apk)

- 노트·폴더를 우클릭해 **탐색기에서 열기**를 고르면 Windows 탐색기가 그 파일을 선택한 채 열립니다. 공백·한글이 든 경로도 정확히 찾아갑니다.
- 시작 화면 설정에 **"닫기 전 열어둔 탭 모두"** 가 생겼습니다. 앱을 다시 켜면 탭 순서와 활성 탭이 그대로 돌아옵니다(그 사이 지워진 노트는 건너뜁니다).
- **Ctrl+Shift+T** 로 방금 닫은 탭을 닫기 전 위치에 되살립니다. 연달아 누르면 계속 거슬러 올라갑니다.
- 노트 이름 변경·폴더 이동·삭제가 저장된 탭 목록에도 바로 반영돼, 다시 켰을 때 없는 경로를 열려고 하지 않습니다.
<!-- INLOCO_RELEASE:4.16.0:END -->

<!-- INLOCO_RELEASE:4.15.1:START -->
### inLoco 4.15.1

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.15.1/inLoco-Setup-4.15.1.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.15.1/inLoco-4.15.1-release.apk)

- 표/수식 바로 윗줄에 속성을 적어 폭을 조절합니다. `widths=1fr,2fr`은 열 너비, `wide`는 그 블록만 전체 폭, `wide widths=2fr,1fr`처럼 한 줄에 같이 쓸 수 있습니다. 단위는 px(화면 고정폭)·mm(PDF에서 실제 크기)·fr(남는 폭을 비율대로), 생략하면 픽셀입니다.
- 비율(fr) 표는 화면과 PDF 모두 폭을 정확히 채우고, 열 경계를 드래그하면 옆 열에서 폭을 가져와 표 전체 크기가 변하지 않습니다. 드래그 결과는 같은 단위로 원문에 저장됩니다.
- PDF 내보내기가 표 열 너비를 반영합니다. 고정폭 합이 페이지를 넘으면 비율을 유지한 채 줄여 열이 잘리지 않습니다.
- PDF에 `:::wide widths=...`와 `:::` 문법이 본문 글자로 인쇄되던 문제를 고쳤습니다.
- 단위 없이 저장된 기존 표(`widths=180,240`)는 그대로 동작하며, 드래그로 저장해도 단위를 임의로 붙이지 않습니다.
<!-- INLOCO_RELEASE:4.15.1:END -->

<!-- INLOCO_RELEASE:4.14.5:START -->
### inLoco 4.14.5

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.14.5/inLoco-Setup-4.14.5.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.14.5/inLoco-4.14.5-release.apk)

- Windows Ctrl+F 검색창을 네이티브 입력으로 교체해 한글 조합과 커서가 뒤집히던 문제를 해결했습니다. 찾아 바꾸기의 '바꿀 내용' 칸도 같은 방식으로 동작합니다.
- 읽기·편집 본문의 기본 글자 크기를 이전 110% 크기로 재기준화했습니다. 배율 표시 100%가 그만큼 크게 보이며, 사용자가 지정한 배율은 그 위에 그대로 적용됩니다.
- 편집 모드 검색이 CRLF 줄바꿈 문서에서 엉뚱한 위치를 잡거나 일부 매치만 강조하던 문제를 고쳤습니다. 파일의 줄바꿈 표기는 저장할 때 그대로 보존합니다.
- Ctrl+F에서 Enter를 계속 눌러도 두 번째 매치에서 멈추던 문제와, 검색을 닫아도 편집기에 강조가 남아 있던 문제를 고쳤습니다.
- 스플릿 모드에서 편집기와 렌더 화면 **양쪽 모두** 검색어를 강조하고, 각 화면이 자기 스크롤로 현재 매치를 보여 줍니다.
- 표 셀에도 본문과 같은 글꼴을 적용하고, 코드는 JetBrains Mono 전용 글꼴로 표시해 코드와 본문을 한눈에 구분할 수 있게 했습니다.
- 인라인 코드(`코드`)와 코드 블록 안의 검색어도 강조합니다. 코드 표기는 그대로 두고 매치 부분의 배경만 칠하며, 검색을 닫으면 강조도 함께 사라집니다.
- 검색창 타이핑이 큰 노트에서 끊기던 문제를 개선하고, 검색창에서 Ctrl+A(전체 선택)로 입력한 검색어를 한 번에 지우거나 복사할 수 있게 했습니다.
<!-- INLOCO_RELEASE:4.14.5:END -->

<!-- INLOCO_RELEASE:4.14.0:START -->
### inLoco 4.14.0

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.14.0/inLoco-Setup-4.14.0.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.14.0/inLoco-4.14.0-release.apk)

- 편집 도구 모음의 중복 도움말 버튼을 제거하고 최상단 도움말 버튼으로 접근 경로를 일원화했습니다.
- 읽기·스플릿 화면 본문에 Pretendard를 적용하고 행간을 5% 넓혀 한글과 영문 가독성을 개선했습니다.
- 순백 테마의 모든 Material 역할색을 무채색으로 구성해 배경과 UI에 남아 있던 청색 기운을 제거했습니다.
- Windows 창 제목에 현재 vault명 또는 단일 파일명을 표시해 Alt+Tab과 작업 표시줄 미리보기에서 창을 구분할 수 있게 했습니다.
<!-- INLOCO_RELEASE:4.14.0:END -->

<!-- INLOCO_RELEASE:4.13.0:START -->
### inLoco 4.13.0

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.13.0/inLoco-Setup-4.13.0.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.13.0/inLoco-4.13.0-release.apk)

- Ctrl+F에서 t_mech, `본문`, C++, x[y]처럼 기호가 포함된 검색어도 읽기 화면에 정확히 하이라이트되도록 수정했습니다.
- Ctrl+F 검색창의 위젯과 포커스를 안정적으로 유지하고 검색 갱신을 지연·통합해 Windows 한글 조합 중 커서와 자모가 뒤집히는 문제를 개선했습니다.
- 검색어를 모두 지우거나 검색창을 닫았을 때 편집 화면에 이전 하이라이트가 남지 않도록 수정했습니다.
<!-- INLOCO_RELEASE:4.13.0:END -->

<!-- INLOCO_RELEASE:4.12.0:START -->
### inLoco 4.12.0

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.12.0/inLoco-Setup-4.12.0.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.12.0/inLoco-4.12.0-release.apk)

- 분량이 큰 문서에서 입력 이벤트 전달과 줄 번호 전체 레이아웃 계산을 지연·통합해 타이핑 지연을 줄였습니다.
- 탭마다 편집기와 실행 취소 기록을 독립적으로 유지해 탭 전환 후에도 Ctrl+Z와 Undo 버튼으로 수정사항을 되돌릴 수 있습니다.
- Undo·Redo 버튼이 Windows WebView의 실제 활성 편집기를 제어하도록 수정했습니다.
<!-- INLOCO_RELEASE:4.12.0:END -->

<!-- INLOCO_RELEASE:4.11.0:START -->
### inLoco 4.11.0

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.11.0/inLoco-Setup-4.11.0.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.11.0/inLoco-4.11.0-release.apk)

- 최근 vault 점프 리스트로 앱을 시작할 때 로그인 세션 복원이 끝난 뒤 첫 동기화를 실행하도록 수정했습니다.
- 서로 다른 로컬·서버 vault의 동기화 이력이 섞이지 않도록 vault 조합별 데이터베이스로 분리했습니다.
- 세션 복원이 지연되면 만료된 로그인 정보로 동기화를 강행하지 않고 안전하게 건너뛰도록 보강했습니다.
- 동기화 DB를 사용자 AppData 앱 지원 폴더 아래에 저장해 실행 위치와 관계없이 안전하게 열도록 수정했습니다.
- DB 상위 폴더를 먼저 생성해 점프 리스트 실행 시 발생하던 SQLite code 14 오류를 방지했습니다.
<!-- INLOCO_RELEASE:4.11.0:END -->

<!-- INLOCO_RELEASE:4.10.0:START -->
### inLoco 4.10.0

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.10.0/inLoco-Setup-4.10.0.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.10.0/inLoco-4.10.0-release.apk)

- 설정의 테마 색 팔레트에 순백 프리셋을 추가했습니다.
- 순백 프리셋과 라이트 모드를 함께 사용하면 앱 화면과 편집 WebView 배경을 정확한 #FFFFFF로 표시합니다.
- 흰색 테마 스와치를 선택해도 선택 표시가 잘 보이도록 검은색 체크 아이콘을 사용합니다.
<!-- INLOCO_RELEASE:4.10.0:END -->

<!-- INLOCO_RELEASE:4.9.0:START -->
### inLoco 4.9.0

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.9.0/inLoco-Setup-4.9.0.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.9.0/inLoco-4.9.0-release.apk)

- 너비 문법이 없는 기존 표는 페이지 본문 너비를 채우는 기본 렌더링을 유지하고, widths 문법을 사용한 표만 열 너비 조절 UI를 표시합니다.
- 너비 조절형 표가 페이지보다 좁을 때 가운데에 배치되며 마지막 열의 오른쪽 경계도 드래그할 수 있습니다.
- 읽기·스플릿 렌더에서 변경한 표 너비와 정렬을 Ctrl+Z로 되돌리고 Ctrl+Shift+Z 또는 Ctrl+Y로 다시 적용할 수 있습니다.
<!-- INLOCO_RELEASE:4.9.0:END -->

<!-- INLOCO_RELEASE:4.8.0:START -->
### inLoco 4.8.0

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.8.0/inLoco-Setup-4.8.0.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.8.0/inLoco-4.8.0-release.apk)

- Android에서 현재 화면 해상도가 지원하는 가장 높은 주사율을 앱 창의 선호 주사율로 요청합니다.
- 모바일 목록과 편집 화면의 다시 그리기 영역을 분리해 스크롤·커서 이동 시 불필요한 전체 repaint를 줄였습니다.
- Android profile 빌드에서 읽기·편집·스플릿별 프레임 p95와 120Hz 기준 초과율을 기록하는 성능 계측을 추가했습니다.
<!-- INLOCO_RELEASE:4.8.0:END -->

<!-- INLOCO_RELEASE:4.7.0:START -->
### inLoco 4.7.0

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.7.0/inLoco-Setup-4.7.0.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.7.0/inLoco-4.7.0-release.apk)

- `## 제목 {toggle}`과 `- 항목 {toggle}` 문법으로 하위 내용을 접고 펼칠 수 있으며 상태는 원문과 분리해 문서별로 유지합니다.
- 렌더된 표의 헤더 메뉴에서 열 기준 오름차순·내림차순 정렬을 실행하면 본문 행만 안정 정렬해 Markdown 원문에 반영합니다.
- 표 열 경계를 드래그해 너비를 바꿀 수 있고 결과는 기존 `:::wide widths=…` 문법에 저장됩니다.
<!-- INLOCO_RELEASE:4.7.0:END -->

<!-- INLOCO_RELEASE:4.6.0:START -->
### inLoco 4.6.0

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.6.0/inLoco-Setup-4.6.0.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.6.0/inLoco-4.6.0-release.apk)

- 일반 저장 시 vault 내부에 `.sync-temp` 폴더를 만들지 않고 같은 폴더의 일회성 임시파일로 안전하게 저장합니다.
- 로컬 전용 vault의 삭제본은 vault 밖 앱 휴지통에 보관해 `.sync-trash`를 만들지 않으며 앱에서 그대로 복원할 수 있습니다.
<!-- INLOCO_RELEASE:4.6.0:END -->

<!-- INLOCO_RELEASE:4.5.0:START -->
### inLoco 4.5.0

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.5.0/inLoco-Setup-4.5.0.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.5.0/inLoco-4.5.0-release.apk)

- `:::wide`와 `:::` 사이의 표 또는 블록 수식을 읽기·스플릿 pane 전체 너비로 렌더합니다.
- 읽기·스플릿 화면의 본문 여백에서도 휠 스크롤이 작동하고 세로 스크롤바를 pane 최우측에 표시합니다.
- 스플릿에서 편집기와 렌더 어느 쪽에 커서를 두고 Ctrl+휠을 사용해도 양쪽 배율을 함께 변경합니다.
<!-- INLOCO_RELEASE:4.5.0:END -->

<!-- INLOCO_RELEASE:4.4.0:START -->
### inLoco 4.4.0

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.4.0/inLoco-Setup-4.4.0.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.4.0/inLoco-4.4.0-release.apk)

- 점프 리스트로 서버용 vault를 열어도 정규화된 vault 식별자로 기존 서버 연결을 복원하고 시작 동기화를 실행합니다.
- Windows에서 동기화 중 창 닫기 또는 Alt+F4를 누르면 완료를 기다리거나 강제 종료할지 확인합니다.
<!-- INLOCO_RELEASE:4.4.0:END -->

<!-- INLOCO_RELEASE:4.3.0:START -->
### inLoco 4.3.0

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.3.0/inLoco-Setup-4.3.0.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.3.0/inLoco-4.3.0-release.apk)

- 표준 `- [ ]` 한글 체크리스트를 일반 불릿보다 먼저 판정해 항상 체크박스로 렌더합니다.
- 스플릿 뷰에서 읽기 모드로 전환해도 오른쪽 렌더 페이지의 스크롤 위치를 유지합니다.
- `**강조**한글`은 본문 글꼴을 그대로 사용하고 굵기만 자연스러운 bold로 표시합니다.
<!-- INLOCO_RELEASE:4.3.0:END -->

<!-- INLOCO_RELEASE:4.2.0:START -->
### inLoco 4.2.0

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.2.0/inLoco-Setup-4.2.0.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.2.0/inLoco-4.2.0-release.apk)

- `**강조**한글`처럼 한글과 붙은 강조가 더 선명한 굵기로 표시됩니다.
- 불릿·숫자·중첩·CRLF 체크리스트가 체크박스로 렌더되고 클릭으로 정확히 토글됩니다.
- 숫자 목록 중간 항목을 추가하거나 삭제하면 아래 번호가 자동으로 다시 정렬됩니다.
- PDF 인용구 안의 문단·목록·체크박스·표·수식·코드가 구조를 유지해 출력됩니다.
- 탭이 많아지면 너비를 줄인 뒤 가로 스크롤로 전환되며, drag & drop으로 탭 순서를 바꿀 수 있습니다.
<!-- INLOCO_RELEASE:4.2.0:END -->

<!-- INLOCO_RELEASE:4.1.0:START -->
### inLoco 4.1.0

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.1.0/inLoco-Setup-4.1.0.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.1.0/inLoco-4.1.0-release.apk)

- 각 탭이 편집 중인 본문·커서·보기 모드와 읽기·편집·스플릿 스크롤 위치를 독립적으로 유지합니다.
- 탭을 옮기거나 다른 메모를 열 때 미저장 경고 없이 작업 상태를 보존하고, 탭 닫기·vault 전환·앱 종료 시에만 저장 여부를 확인합니다.
<!-- INLOCO_RELEASE:4.1.0:END -->

<!-- INLOCO_RELEASE:4.0.0:START -->
### inLoco 4.0.0

- [Windows Setup](https://github.com/tystarme/inLoco_release/releases/download/v4.0.0/inLoco-Setup-4.0.0.exe)
- [Android APK](https://github.com/tystarme/inLoco_release/releases/download/v4.0.0/inLoco-4.0.0-release.apk)

- 인라인 코드를 주황 계열 색상으로 구분해 본문과 더 쉽게 구별할 수 있습니다.
- 테마 색상 변경이 Windows WebView 편집기의 커서·선택·거터·스크롤바에 즉시 반영됩니다.
- 설정에서 운영체제 기본 맞춤법 검사를 켜거나 끌 수 있습니다.
- 빌드·GitHub Release 업로드·버전별 패치노트가 누적되는 릴리즈 README 갱신을 한 명령으로 수행하는 자동화를 추가했습니다.
<!-- INLOCO_RELEASE:4.0.0:END -->
<!-- INLOCO_RELEASES_END -->
