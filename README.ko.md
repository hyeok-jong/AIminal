<img src="screenshots/icon.png" width="128" height="128" alt="AIminal 앱 아이콘: 둥근 귀 둘이 달린 터미널 화면, 눈은 초록 ❯ 프롬프트와 _ 커서">

# AIminal

[English](README.md) | **한국어**

**여러 머신에서 여러 tmux 세션을, 그 안에서 여러 Claude Code를 돌리는 사람을 위한 macOS 터미널.** 내 Mac, SSH 서버, 그 안의 docker 컨테이너에 흩어진 세션을 한 창에서 보고, Claude가 끝나는 순간을 알고, 터미널을 나란히 열고, 앱을 떠나지 않고 원격 파일을 보고·고치고·내려받고·올립니다.

> 상태: **공개 베타**, 베타 기간에는 무료. · 📖 **[사용설명서](GUIDE.ko.md)** · **[Guide (English)](GUIDE.md)**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/setup-dark.svg">
  <img src="screenshots/setup.svg" alt="내 환경: MacBook Air 여러 대가 SSH로 Mac mini와 GPU 연구 서버 두 대에 붙는다. Mac mini는 tmux 세션 여러 개와 Claude Code 여러 개를 동시에 돌린다. 각 서버에는 호스트의 관리자 tmux 하나와 docker 컨테이너 여러 개가 있고 컨테이너마다 그 안에 tmux가 있다. 내 컨테이너에서는 Claude Code도 돈다. AIminal은 이 모두를 창 하나에 보여 준다.">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/ko/files-dark.png">
  <img src="screenshots/ko/files.png" alt="AIminal: 사이드바에 이 Mac·GPU 서버·docker 컨테이너의 세션, 파일 트리, 터미널에서 작업 중인 Claude Code, 옆에 렌더링된 README">
</picture>

<img src="screenshots/ko/tour.gif" alt="25초 둘러보기: 모든 세션이 모인 홈, Claude 완료 알림, 파일 트리, 마크다운 메시지를 써서 Claude에게 보내기, 두 머신 나란히 보기, deploy.sh 편집, 컨테이너에서 진행 막대와 함께 받기, 실시간 GPU 상태, ⌘K 팔레트">

## 핵심 기능

| | |
|---|---|
| 🏠 **모든 tmux 세션의 홈** | 이 Mac, SSH 서버, 그 안의 docker 컨테이너에 있는 모든 세션을 한 창에 실시간 카드로 |
| 🤖 **Claude Code가 끝나면 알려줌** | **작업 중**·**완료**·**확인 필요**(권한 허락)를 탭과 사이드바에서 색과 글자로 구분하고, 사용 한도 도달(풀리는 시간까지)과 어떤 모델인지까지 보여 줌. 원격 서버나 컨테이너 안이라도 끝나거나 확인이 필요한 순간 알림. 선택 기능인 Claude Code 훅을 넣으면 정확해지고, 칸 머리줄에 **5시간·주간 사용량 막대**도 생김. 머신·세션마다 알림을 따로 정할 수 있고, 툴바의 **알림** 버튼으로 배너·소리·Dock 개수를 바로 켜고 끔 |
| ✍️ **여러 줄 프롬프트** | 터미널 아래 **Claude에게 보낼 글** 버튼을 누르면 글상자가 펼쳐짐. 마크다운·코드 블록이 든 긴 프롬프트를 쓰고 미리 본 뒤 ⌘↩로 Claude에게 메시지 하나로 |
| 🗂 **터미널 옆 파일 트리** | ⇧⌘E. 보이는 폴더를 한 단계씩 펼치기, 한 번에 모두 접기. 새로 만들기·이름 바꾸기·옮기기(폴더로 끌어다 놓기)·복제·삭제, .으로 시작하는 파일은 **보기 ▾ → 숨김 파일 보기**(⇧⌘.). 세션의 폴더를 따라감. Mac·서버·컨테이너 모두. 파일을 오른쪽 클릭해 Claude에게 `@경로`로 넘기기 |
| ✏️ **vim 없이 파일 편집** | `.md`, `.html`, `.sh`, `.py`, `.json`, `.yaml`… 더블클릭하면 터미널 옆에 구문 색상과 함께 열림. Markdown·HTML 미리보기, PDF·그림·Jupyter 노트북·엑셀·워드·파워포인트·CSV 표도 바로 보기, PDF와 그림은 두 손가락 벌리기나 ⌘= / ⌘-로 확대, 연 파일은 바뀌면 저절로 새 판, ⌘S로 서버에 바로 저장 |
| ⬇️⬆️ **다운로드와 업로드** | 오른쪽 클릭으로 파일·폴더를 원하는 폴더에 내려받고(폴더는 zip 하나로도), ⌘클릭·⇧클릭으로 여러 개를 골라 한 번에 받기. Finder에서 끌어다 올리기. 파일·폴더 크기는 누를 때 계산. 속도·지난 시간·남은 시간·끝 예상 시각이 보이는 진행률과 취소 버튼 |
| 🪟 **칸마다 탭 줄이 있는 나란히 보기** | ⌘D, 나누기 버튼, 또는 탭을 다른 칸으로 드래그. 좌우 또는 위아래, 최대 여섯 칸, 가름선을 끌어 크기 조절. 두 서버의 Claude를 동시에 지켜보기. 탭을 별도 창으로 분리해 다른 모니터에 두기 |
| ⏱ **시계와 머신 상태** | 툴바에 시각, 날짜, 이 Mac의 CPU, 메모리, 디스크. 홈에는 연결된 모든 머신의 CPU, 메모리, 디스크를 나란히. 서버 화면에는 그 서버의 부하와 GPU별 사용률, 온도까지 |
| 🔍 **크기 세 가지: 터미널, 글상자, 나머지 전부** | ⌘= / ⌘-가 클릭한 곳에 따라 터미널 글자, 글상자, 또는 나머지 전부(사이드바·머리줄·편집기·파일 트리)를 모든 탭에서 한꺼번에 키우고 줄임. 지금 크기(**13pt**, **100%**)가 패널마다 보임. ⌃⌘= / ⌃⌘-는 늘 나머지 전부를 (85–150%) |
| 🐳 **docker 컨테이너도 일급** | 컨테이너에 대신 들어가고, 그 안의 tmux 세션을 찾아 탭으로 열고, 안에 새 세션도 만들어줌 |
| 💾 **지금 구성을 프리셋으로** | 버튼 하나로 이 Mac·서버·컨테이너에 떠 있는 세션을 폴더와 `claude`까지 채워 프리셋으로. 자동 시작으로 한 번에 다시 띄움 |
| 🔐 **서버에 부담 없는 SSH** | `~/.ssh/config`를 그대로 사용, 키·비밀번호 모두, 머신당 연결 하나를 공유, 잠자기·네트워크 끊김 뒤 저절로 다시 연결. 서버에는 tmux 말고 설치할 것 없음(파일 전송은 어디에나 있는 `tar`, GPU 표시는 `nvidia-smi`가 있는 서버에서) |
| 👋 **1분이면 준비** | 시작 화면이 tmux·세션·SSH 머신을 찾아 주고 나머지를 안내. Claude 여러 개가 일해도 CPU를 거의 안 씀: 터미널은 GPU로 그리고, 안 보이는 탭은 비용 없음 |

## 화면으로 보기

### 모든 세션, 하나의 홈
내 Mac, 서버, 그 안의 컨테이너에 있는 모든 tmux 세션을 실시간 카드로. 각각의 Claude 상태와, 끝난 세션에는 🔔.

<img src="screenshots/ko/home.gif" alt="홈: 모든 tmux 세션이 실시간 미리보기 카드로, Claude가 끝나면 카드에 종과 완료 칩">

### 두 머신을 나란히
내 Mac의 Claude와 GPU 서버 컨테이너 안의 Claude를 옆에 나란히. 칸마다 자기 탭 줄이 있습니다: 탭을 다른 칸으로 끌거나 가장자리에 놓아 새 칸을 만들고, ⌘D를 누르거나, 나누기 버튼을 쓰면 됩니다. 최대 여섯 칸, 가름선을 끌어 크기 조절, ⌘=는 모든 칸의 터미널 글자를 함께. 칸마다 **Claude에게 보낼 글** 상자가 따로 있습니다.

<img src="screenshots/ko/split.gif" alt="gpu-box 컨테이너 세션을 이 Mac의 Claude 옆에 열고, 가름선을 끌고, 위아래 배치로 바꾸는 모습">

### 탭 하나를 별도 창으로
나란히 보기가 좁으면 탭 줄의 **분리**로 지금 보는 탭(터미널, 파일, PDF)을 별도 창으로 떼어 다른 모니터에 둘 수 있습니다. 세션은 그대로 돕니다. **합치기**를 누르거나 그 창을 닫으면 탭이 메인 창으로 돌아옵니다.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/ko/popout-dark.png">
  <img src="screenshots/ko/popout.png" alt="api-server Claude 세션이 있는 메인 창과, 그 앞에 GPU 서버의 ml-train 세션을 담은 별도 창. 그 창의 탭 줄에 합치기 버튼">
</picture>

### Claude에게 문서처럼 쓰기
긴 프롬프트를 터미널 한 줄에 넣을 필요가 없습니다. 모든 터미널 아래 **Claude에게 보낼 글** 버튼을 누르면 문단·마크다운·코드 블록을 쓸 수 있는 글상자가 펼쳐지고, ⌘↩로 Claude에게 메시지 하나로 보냅니다. 새 탭은 글상자가 펼쳐진 채로 시작합니다.

<img src="screenshots/ko/compose.gif" alt="Claude Code 터미널 아래 글상자에 목록과 코드 블록이 든 마크다운 메시지를 쓰고 ⌘↩로 보내는 모습: 글이 Claude 입력으로 올라가고 상자가 비워짐">

### 머신이 뭘 하는지 바로 보기
툴바에 시각과 이 Mac의 CPU·메모리·디스크가 늘 보이고, 서버 화면에는 부하·메모리·디스크와 GPU마다의 사용률·온도가 나옵니다.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/ko/stats-dark.png">
  <img src="screenshots/ko/stats.png" alt="툴바: 시각·날짜, 이 Mac의 CPU·RAM·디스크, AIminal 자신의 CPU·RAM, 파일·업데이트·알림·로그 버튼">
</picture>

<img src="screenshots/ko/machine.gif" alt="GPU 서버 화면: 부하·메모리와 GPU 두 개의 사용률·온도가 실시간으로 바뀜">

### 크기 세 가지: 터미널, 글상자, 나머지 전부
⌘=와 ⌘-는 마지막에 클릭한 곳에 듭니다. 터미널 글자, 글상자, 또는 나머지 전부(사이드바·머리줄·편집기·파일 트리)이고, 모든 탭이 같은 크기가 됩니다.

<img src="screenshots/ko/zoom.gif" alt="⌘=로 클릭한 곳만 커짐: 파일 트리, 이어서 글상자">

### vim 없이 편집
파일 트리에서 스크립트나 설정 파일을 더블클릭해 터미널 옆에서 구문 색상과 함께 고치고, ⌘S로 서버에 바로 저장.

<img src="screenshots/ko/files.gif" alt="파일 트리에서 폴더를 펼치고 README.md를 터미널 옆에서 미리 본 뒤 deploy.sh를 구문 색상과 함께 편집하는 모습">

### 서버에서 결과 가져오기
컨테이너에서 체크포인트나 폴더 전체를 진행률과 함께 내려받고, Finder에서 파일을 떨어뜨려 올리고, 결과는 렌더링된 Markdown으로 읽기.

<img src="screenshots/ko/transfer.gif" alt="컨테이너에서 1.84GB 체크포인트가 진행 막대와 함께 내려오고 데이터셋이 올라간 뒤 RESULTS.md가 터미널 옆에 렌더링되는 모습">

### Claude 상태를 한눈에
Claude Code 세션마다 **작업 중**, **확인 필요**(권한 허락을 기다림), **완료**가 탭·카드·사이드바에 모델 이름과 함께 보입니다. 끝나거나 나를 부르면 알림이 오고, 칸 머리줄에는 5시간·주간 사용량이 보입니다.

<img src="screenshots/ko/claude.gif" alt="api-server 세션에서 Claude가 일하다 Bash 명령 허락을 물으면 탭이 빨간 확인 필요로 바뀌고, 끝나면 완료로 바뀌는 모습">

### docker 컨테이너까지
머신마다 그 안의 컨테이너와 컨테이너 안 tmux 세션이 함께 보입니다. 열기, 새 세션 만들기, Claude 훅 설치도 그 자리에서.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/ko/containers-dark.png">
  <img src="screenshots/ko/containers.png" alt="홈: GPU 서버 아래에 컨테이너가 들어가 있고 각각 tmux 세션 카드가 있는 모습">
</picture>

### 열어 둔 세션을 프리셋으로
지금 열어 둔 세션을 한 번에 프리셋으로 저장하면 다음엔 클릭 한 번으로(또는 AIminal을 열 때 저절로) 다시 띄웁니다. 프리셋은 iCloud Drive 같은 원하는 폴더에 두어 모든 Mac에서 씁니다.

<img src="screenshots/ko/presets-dark.png" alt="세션을 프리셋으로 저장: 이 Mac·서버·컨테이너의 열린 세션 목록과 체크 상자">

<table>
<tr>
<td><picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/ko/ssh-host-dark.png">
  <img src="screenshots/ko/ssh-host.png" alt="원격 머신: tmux 세션, 컨테이너, 편집 가능한 ssh 설정">
</picture></td>
<td><picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/ko/palette-dark.png">
  <img src="screenshots/ko/palette.png" alt="⌘K 명령 팔레트로 세션·머신·명령 검색">
</picture></td>
</tr>
<tr>
<td align="center"><code>~/.ssh/config</code>의 머신들</td>
<td align="center">⌘K로 어디든 바로 이동</td>
</tr>
<tr>
<td><picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/ko/hints-dark.png">
  <img src="screenshots/ko/hints.png" alt="⌘를 누르고 있으면 모든 버튼·탭·세션에 단축키가 보이는 모습">
</picture></td>
<td><picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/ko/menubar-dark.png">
  <img src="screenshots/ko/menubar.png" alt="메뉴 막대 팝오버: 모든 머신의 세션과 Claude 배지">
</picture></td>
</tr>
<tr>
<td align="center">⌘를 누르면 단축키가 전부 보임</td>
<td align="center">메뉴 막대에서도 전부</td>
</tr>
</table>

## 왜 만들었나

제 하루는 tmux 위에서 돌아가는데, 터미널 창 하나로 감당하기엔 머신이 너무 많습니다. 실제 제 환경은 이렇습니다(이 페이지 맨 위 그림):

- **Mac mini 한 대**가 주 개발 머신. 프로젝트마다 tmux 세션이 하나씩 있고, 그중 여러 개가 동시에 Claude Code를 돌립니다
- **MacBook Air 여러 대**는 밖에서 일할 때용. 자기 세션은 없고 SSH로 Mac mini와 서버들에 붙으니, 실제 작업은 늘 그쪽에 남아 있습니다
- **GPU 연구 서버 두 대**에는 SSH로. 관리자라서 호스트에 tmux 하나, 그리고 연구실 사람들을 위해 띄워 둔 docker 컨테이너 여러 개가 있고 컨테이너마다 그 안에 또 tmux가 있습니다. 제 연구는 제 컨테이너 안에서 tmux + Claude Code로 합니다

보통 터미널에서는 이 모든 관리를 손으로 해야 했습니다. 어느 세션이 어느 머신, 어느 컨테이너 안에 있지? 저 세션의 Claude는 끝났나, 아직 돌고 있나, 내 답을 기다리나? 그 프로젝트의 폴더와 명령이 뭐였더라? `ssh`, `docker exec`, `tmux ls`, `tmux attach -t …`를 계속 반복해서 치고 있었습니다.

AIminal은 그래서 만든 앱입니다:

- **tmux 세션을 편하게 관리.** 모든 세션이 실시간 미리보기가 있는 카드. 열기·이름 바꾸기·창 나누기·닫기를 클릭 한 번에. 탭을 닫아도 작업은 절대 죽지 않음
- **매일 시작하는 것은 프리셋으로.** 머신 + 폴더 + 시작 명령(예: `claude`)이 클릭 한 번이 되고, AIminal이 켜질 때 알아서 시작할 수도 있음
- **Claude가 끝나면 알기.** 어느 세션이 Claude Code를 돌리는지, 작업 중인지 끝났는지 보고, 끝나면 알림. 원격 서버라도
- **여러 머신, 한 창.** `~/.ssh/config`의 머신들이 이 Mac 옆에 나란히. 리눅스 서버든 다른 Mac이든. 한 번 연결하면 각 머신에서 도는 모든 tmux 세션이 보이고, 어느 것이든 탭으로 열림
- **그 안의 컨테이너까지.** 실제 작업은 한 단계 더 안쪽, 서버의 docker 컨테이너에서 일어나곤 합니다. AIminal은 tmux는 서버에 두고 컨테이너에는 대신 들어가며, 그 안의 Claude가 끝나는 것도 압니다
- **터미널이 아니라 홈.** 지금 돌아가는 모든 것의 개요에서 시작해, AIminal의 터미널로 바로 들어가기

## 기능

- **홈**: 세션마다 카드, 실시간 미리보기, 지금 돌아가는 것의 요약이 있는 시작 화면
- **내장 터미널**: 어떤 tmux 세션이든 AIminal 안의 진짜 터미널에서 탭으로 열기. 탭마다 어느 머신·컨테이너인지 표시되고 GPU로 그립니다. tmux 없는 일반 터미널도 가능(⌘T)
- **명확한 닫기 동작**: 탭 닫기(분리)는 세션을 계속 돌리고, Claude 종료(/exit)는 Claude만 끝내고, 세션 끝내기는 전부 끝냄. 머신이 끊기면 "세션 끝남"이 아니라 **연결이 끊겼습니다**와 **다시 연결**
- **키보드 우선**: ⌘를 누르고 있으면 모든 단축키가 보이고, ⌘K로 세션·머신·명령 어디로든, ⌘1…⌘9로 탭, ⌥⌘← / ⌥⌘→로 칸 사이, ⌘S로 지금 고치는 편집기 저장(⌥⌘S는 모두 저장), ⌘F로 편집기에서 찾기, ⌘= / ⌘-로 클릭한 곳(터미널·글상자·나머지 전부)의 크기를 모든 탭에서, ⌃⌘= / ⌃⌘-로 화면 전체 크기. 메뉴 막대의 **세션**·**머신** 메뉴에 오른쪽 클릭 메뉴와 같은 동작이 다 있음
- **Claude Code 인식**: 어느 세션이 Claude(또는 `happy claude`)를 돌리는지, 작업 중인지 끝났는지, docker 컨테이너 안이라도 보임. Claude가 끝나거나, 권한 확인을 기다리거나(선택 기능 Claude Code 훅, 머신마다 한 번 클릭), 사용 한도에 걸리면(풀리는 시간과 함께) 알림, 5시간·주간 한도를 얼마나 썼는지(칸 머리줄의 막대와 퍼센트), Claude마다 어떤 모델을 쓰는지(**Claude · Fable 5.1**)와 머신마다 어떤 계정·플랜으로 로그인돼 있는지 표시, **Claude 종료(/exit)**로 깔끔하게 끝내기
- **머신**: 이 Mac과 `~/.ssh/config`의 머신들이 사이드바에 나란히. 연결(키 또는 비밀번호)하면 각 머신의 tmux 세션을 보고 열 수 있고, 머신 추가·편집도 앱 안에서. 머신당 SSH 세션 하나만 유지하므로 서버에는 로그인 한 번으로 보임. 연결 오류에는 할 일을 알려 주고, 잠자기·Wi-Fi 끊김 뒤에는 저절로 다시 연결(원치 않으면 **재시도 멈춤**)
- **docker 컨테이너**: tmux는 서버에 두고 작업은 컨테이너 안에서. 세션이나 프리셋에 컨테이너를 지정하면 AIminal이 `docker exec`로 대신 들어감(폴더와 시작 명령까지). 컨테이너 *안에서* 도는 tmux 세션도 찾아 `docker exec -it <컨테이너> tmux attach`로 열어주고, 사이드바·홈·머신 화면에서 컨테이너 안에 새 tmux 세션을 만들 수 있음. 머신 화면에 실행 중인 컨테이너 목록
- **파일 트리**(⇧⌘E, 기본 표시): 세션의 폴더를 따라가는 폴더 트리가 터미널 옆에. 이 Mac, SSH 머신, 컨테이너 안 모두. 파일을 오른쪽 클릭해 경로를 터미널에 넣기(Claude에는 `@경로`). 파일·폴더 만들기·이름 바꾸기·옮기기(폴더로 끌어다 놓기)·복제·삭제, 숨김 파일 보기, 화살표 키로 이동, 파일·폴더 다운로드(⌘클릭·⇧클릭으로 여러 개 한 번에), Finder에서 끌어다 업로드, 진행률·속도·남은 시간과 취소
- **내장 편집기**(구문 색상): 텍스트 파일(`.md`, `.html`, `.sh`, `.py`, `.json`, `.yaml`, …)을 더블클릭하면 터미널 옆에 열림. Markdown·HTML은 실시간 미리보기. PDF와 그림은 두 손가락 벌리기나 ⌘= / ⌘-로 확대, 축소(⌘0은 칸에 맞춤). PDF는 쪽 번호를 보여 줌. 연 파일은 디스크에서 바뀌면 보던 자리 그대로 저절로 새 판을 읽음(저장 안 한 고친 글이 있으면 그대로 둠). PDF·그림·Jupyter 노트북(셀·출력·그래프)·Office/iWork 문서(엑셀·워드·파워포인트·Numbers·Pages·Keynote)는 보기 전용으로, CSV·TSV는 표로 열리고, SVG도 미리보기. ⌘S로 머신이나 컨테이너에 다시 저장하고, 연 뒤 파일이 바뀌었으면 경고. 그 밖의 파일은 해당 앱으로, SSH 머신이면 VS Code Remote로
- **나란히 보기**: ⌘D로 지금 터미널 옆에 새 터미널(⇧⌘D는 아래). 칸마다 자기 탭 줄이 있어(편집기 그룹처럼) 탭을 칸 사이로 끌어 옮기고, 머리줄의 나누기 버튼으로 어떤 탭이나 세션이든 옆에 엶. 터미널과 파일을 최대 여섯 칸까지, 좌우 또는 위아래로, 가름선을 끌어 크기 조절. **분리**로 탭을 별도 창에 띄워 다른 모니터에 두고, **합치기**로 되돌림
- **여러 줄 입력**(터미널 아래 **Claude에게 보낼 글** 버튼, 또는 ⇧⌘M): 글상자에 마크다운·코드 블록이 든 긴 프롬프트를 쓰고, 미리 본 뒤 ⌘↩로 Claude에게 메시지 하나로 보내기
- **스니펫**: 터미널 아래 버튼 한 번으로 글자 입력(`/clear`, `/compact`, …)
- **tmux 관리**: 세션 만들기, 세션·창 이름 바꾸기, 창 만들기·닫기
- **기본은 AIminal에서 열기**, iTerm2·Terminal·cmux·Ghostty·WezTerm·kitty·Alacritty로도 클릭 한 번에
- **프리셋과 자동 시작**: 머신·폴더·시작 명령을 저장해 두고, 로그인 때 세션을 띄우기. 떠 있는 세션(이 Mac·SSH·컨테이너)을 한 번에 프리셋으로. iCloud Drive에 Mac마다 파일로 두고 다른 Mac의 프리셋을 한 번에 읽어 오기(그 Mac 자체의 세션은 SSH로 그 Mac에서 열림)
- **자동 업데이트**: 새 버전을 확인해 클릭 한 번에 업데이트(여러 조각으로 나눠 빠르게 받고 진행 막대 표시). tmux 세션은 계속 돌아감
- **시계와 상태**: 툴바에 시각, 날짜, 이 Mac의 CPU, 메모리, 디스크. 홈에 연결된 모든 머신의 CPU, 메모리, 디스크. 서버 화면에 CPU, 부하, 메모리, 디스크, GPU(사용률, 온도). 서버에 설치할 것은 없습니다
- **메뉴 바와 Dock**, 영어·한국어 UI, 다크·라이트, 시스템 강조색과 상관없이 늘 같은 초록 강조색, '동작 줄이기'를 켜면 움직임 없음

## 설치

macOS 15 이상(Apple Silicon 또는 Intel)과 [tmux](https://github.com/tmux/tmux)(`brew install tmux`)가 필요합니다.

```sh
curl -fsSL https://raw.githubusercontent.com/hyeok-jong/AIminal/beta/install.sh | bash
```

스크립트는 최신 릴리스를 내려받아 체크섬을 확인하고 `/Applications`(또는 `~/Applications`)에 AIminal을 설치합니다.

**수동 설치:** [Releases](https://github.com/hyeok-jong/AIminal/releases)에서 `AIminal-<버전>.zip`을 받아 `/Applications`에 풉니다. AIminal은 아직 Apple 공증을 받지 않아 첫 실행이 막힙니다. **시스템 설정 → 개인정보 보호 및 보안 → 그래도 열기**로 허용하거나, 다음을 실행하세요:

```sh
xattr -dr com.apple.quarantine /Applications/AIminal.app
```

## 프리셋

프리셋은 자주 시작하는 세션입니다: 머신, 폴더, 시작 명령. 홈에서 클릭 한 번으로 시작하거나, **자동 시작**으로 표시해 AIminal이 켜질 때 띄웁니다. 새로 설치하면 홈 폴더에서 Claude Code를 여는 `example` 프리셋이 들어 있습니다. 사이드바에서 고치거나 지우면 됩니다.

**프리셋** 옆 **실행 중인 세션 저장…**은 지금 떠 있는 세션들을 한 번에 프리셋으로 만듭니다: 이 Mac, SSH, 컨테이너 안 tmux, 머신 tmux에서 `docker exec`로 들어간 경우까지, 폴더와 `claude`를 채워서. **자동 시작에 넣기**를 켜면 지금 구성을 버튼 하나로 다시 띄웁니다.

사이드바 **프리셋** 옆 **폴더**로 원하는 폴더(예: iCloud Drive)에 Mac마다 파일 하나로 저장하고, 다른 Mac의 프리셋을 한 번에 읽어 올 수 있습니다.

프리셋은 `~/.config/aiminal/config.json`에 저장되므로 직접 써도 됩니다:

```json
"presets": [
  { "name": "api-server", "path": "~/dev/api-server", "command": "claude", "autostart": true },
  { "name": "notebook", "path": "~/research", "command": "jupyter lab", "device": "gpu-box" },
  { "name": "train", "path": "/workspace/train", "command": "claude", "device": "gpu-box", "container": "research" }
]
```

`device`는 `~/.ssh/config`의 `Host` 이름입니다. 이 Mac이면 빼면 됩니다. `container`를 쓰면 tmux는 머신에 남고 세션은 `docker exec -it -w <path> <container> bash -lc '<command>; exec bash -l'`로 실행되므로, `path`는 컨테이너 안의 폴더입니다.

## 설정

설정은 `~/.config/aiminal/config.json`에 있습니다. 설정 창은 ⌘,로 엽니다.

**로그:** 오류와 경고는 `~/Library/Logs/AIminal/aiminal.log`에 남습니다. 로그 창은 ⇧⌘L.

**SSH:** AIminal은 `~/.ssh/config`에서 호스트를 읽습니다. 앱에서 호스트를 고치면 바뀐 줄만 다시 쓰고, 이전 파일은 `~/.ssh/config.aiminal-backup`으로 남깁니다. SSH 비밀번호는 절대 저장하지 않습니다. 비밀번호가 필요한 호스트는 터미널 탭에서 한 번 로그인하면 그 연결을 계속 다시 씁니다(마지막 사용 뒤 30분까지 유지).

**cmux:** cmux는 기본적으로 자기가 띄운 프로세스의 소켓 연결만 받습니다. AIminal이 cmux에 워크스페이스를 열게 하려면 cmux **Settings → Automation**에서 소켓 접근을 `password`로 바꾸고, 같은 비밀번호를 AIminal의 **설정 → 외부 터미널**에 넣으세요.

## 개인정보

AIminal에는 사용 통계·분석 기능이 없습니다. 스스로 연결하는 곳은 내 SSH 머신과 (업데이트 확인용) GitHub뿐입니다. 각 머신에서는 tmux 상태, pane 아래 프로세스(와 `happy`·`docker exec` 명령줄), CPU·부하·메모리·GPU·디스크 사용량, pane 화면 아래쪽, 실행 중인 컨테이너, `~/.claude.json`의 계정·요금제, Claude Code 세션 파일의 모델 이름만 읽고 대화 내용이나 토큰은 읽지 않습니다. SSH 비밀번호는 저장하지 않습니다. 자세한 내용: [파일과 개인정보](GUIDE.ko.md#파일과-개인정보).

## 피드백

버그 신고와 기능 요청은 [Issues](https://github.com/hyeok-jong/AIminal/issues)에 남기거나, 앱의 도움말 → **문제 신고…**를 쓰세요(버전 정보가 채워집니다).

## 라이선스

AIminal은 독점 소프트웨어이며 베타 기간에는 무료로 쓸 수 있습니다. [LICENSE](LICENSE)를 보세요.
