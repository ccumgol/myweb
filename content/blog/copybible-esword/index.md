---
title: "copyBible — e-Sword 성경 모듈 가져오기"
date: 2026-11-27T09:00:00-05:00
url: "/copyBible/e-sword/"
aliases: ["/copybible/e-sword/"]
summary: "e-Sword 형식의 성경 모듈 파일(.bbli · .bblx)을 copyBible 의 새 역본으로 가져오는 방법을 그림과 함께 안내합니다."
showDate: false
showReadingTime: false
showTableOfContents: false
build:
  list: never
draft: false
---

[← copyBible 홈](/copyBible/) · [English](/en/copyBible/e-sword/)

e-Sword 형식의 성경 모듈 파일(.bbli · .bblx)을 copyBible 에 새 역본으로 더할 수 있습니다. 맥과 윈도우의 copyBible 1.1 이상에서 됩니다.

> **저작권 역본은 가져오지 마세요** — e-Sword 에서 무료로 받는 저작권 역본은 출판사가 e-Sword 안에서 쓰도록 허락한 본문입니다. copyBible 1.2.1 부터는 모듈에 출판사 허락 · 무단 복제 금지 문구가 있으면 가져오지 않습니다(스토어 심사를 거쳐 곧 업데이트됩니다). 공개 영역 역본(KJV 등)과 직접 만든 모듈은 그대로 가져올 수 있습니다.

앱에 기본으로 들어 있는 역본은 저작권이 끝난 개역한글과 KJV 입니다. 다른 역본은 **쓸 권리가 분명한 경우에만** 더해 주세요 — 공개 영역 역본(KJV 등), 직접 만든 모듈, 출판사가 허락한 역본처럼요. e-Sword 에서 무료로 받은 저작권 역본은 e-Sword 안에서만 쓰도록 허락된 것일 수 있습니다. copyBible 은 잠긴 모듈을 풀지 않고, 1.2.1 부터는 출판사 허락 · 무단 복제 금지 문구가 있는 모듈을 가져오지 않습니다.

## 1. 모듈 파일 찾기

**맥 (e-Sword X)** — 성경 모듈(.bbli)은 이 폴더에 있습니다.

```text
~/Library/Containers/net.e-sword.e-Sword-X/Data/Library/Application Support
```

**윈도우 (e-Sword)** — 성경 모듈(.bblx)은 보통 이 폴더에 있습니다. 다른 곳에 설치했다면 e-Sword 의 **Options › Resource Settings** 에서 위치를 확인하세요.

```text
C:\Program Files (x86)\e-Sword
```

## 2. [파일 선택…] 으로 모듈 고르기

메뉴바(윈도우는 알림 영역)의 copyBible 아이콘 › **환경설정** › **역본** 탭에서 **파일 선택…** 을 누릅니다.

![copyBible 환경설정의 역본 탭. 성경 파일 올리기 아래 '파일 선택…' 단추가 표시되어 있다](esword-choose-ko.webp)

- **맥** — 파일 고르기 창이 뜨면 **⌘⇧G** 를 누르고, 위 경로를 붙여 넣은 뒤 Return 을 누릅니다. 더할 .bbli 파일을 고르고 **열기** 를 누릅니다.
- **윈도우** — 파일 고르기 창 위쪽 주소 칸에 위 경로를 붙여 넣고 Enter 를 누릅니다. 더할 .bblx 파일을 고르고 **열기** 를 누릅니다.

1.2.0 부터는 같은 화면의 **e-Sword 모듈 가져오는 법** 을 펼치면 이 안내와 [경로 복사] 단추가 나옵니다. 위 그림은 1.2.0 화면입니다.

## 3. 새 역본으로 더해집니다

![역본 목록 맨 아래에 e-Sword 에서 가져온 'King James Version (kjv.bbli)' 이 켜진 채로 더해진 화면](esword-done-ko.webp)

- 역본 이름 · 약어 · 저작권 문구를 함께 가져오고, 스트롱 번호와 각주 표시는 빼고 본문만 넣습니다.
- 더한 역본은 바로 켜져 검색창에서 나란히 보이고, 함께 복사됩니다.
- 이름은 **이름 바꾸기** 로 고치고, **빼기** 로 지울 수 있습니다. 원래 모듈 파일은 그대로 남습니다.

위 그림은 e-Sword X 에 들어 있는 KJV 모듈(퍼블릭 도메인)을 실제로 가져온 화면입니다.

## 가져오지 못할 때

- **잠긴 모듈** — e-Sword 안에서만 열리도록 잠긴 모듈은 가져올 수 없습니다.
- **저작권 역본** — 모듈에 출판사 허락 · 무단 복제 금지 문구가 있으면 가져오지 않습니다(1.2.1 부터). 저작권이 끝났더라도 옛 문구가 붙은 모듈은 함께 막힙니다 — 개역한글과 KJV 는 앱에 이미 들어 있습니다.
- **폴더가 보이지 않을 때 (맥)** — Library 폴더는 숨겨져 있어 그냥 찾아 들어가기 어렵습니다. ⌘⇧G 로 경로를 직접 넣어 주세요.
- 그 밖의 문제는 [지원 페이지](/copyBible/support/) 의 이메일로 알려 주세요.

<small>e-Sword 는 Rick Meyers 의 상표입니다. copyBible 은 e-Sword 와 관계가 없으며, e-Sword 가 만들거나 보증한 앱이 아닙니다.</small>

---

[copyBible 홈](/copyBible/) · [지원 · 문의](/copyBible/support/) · [개인정보 처리방침](/copyBible/privacy/)
