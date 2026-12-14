# Vampire: The Masquerade 뉴욕 2부작 한글패치

VtM: Coteries of New York / Shadows of New York 비공식 한글패치입니다.

**대상:** Steam판 Coteries of New York, Shadows of New York

두 편의 스토리 대사 19,346개와 메뉴·UI 649개를 한국어로 바꿉니다(Coteries 13,696개, Shadows 5,830개 적용). 대화 말투는 인물 관계에 맞춰 검수했고, END NIGHT 버튼을 '밤 종료'로 바꿨습니다. 글꼴은 Noto Sans KR·Noto Serif KR로 폴백을 붙였습니다.

## 받기

- [VtM-Coteries-of-New-York-Korean-Patch-v1.10.zip](https://github.com/m4k2g1p9-coder/vtm-new-york-korean-patch/releases/download/v1.10/VtM-Coteries-of-New-York-Korean-Patch-v1.10.zip)
- [VtM-Shadows-of-New-York-Korean-Patch-v1.10.zip](https://github.com/m4k2g1p9-coder/vtm-new-york-korean-patch/releases/download/v1.10/VtM-Shadows-of-New-York-Korean-Patch-v1.10.zip)

v1.10에서는 게임 폴더를 확인하고 고를 수 있는 설치 창을 넣었습니다. 번역 내용은 v1.0과 같아서, v1.0을 이미 설치했다면 다시 설치할 필요가 없습니다.

[Releases](https://github.com/m4k2g1p9-coder/vtm-new-york-korean-patch/releases)에서도 받을 수 있습니다.

## 설치

1. 게임을 완전히 종료합니다.
2. ZIP을 새 폴더에 모두 풉니다. 안에 든 `data.zip`은 풀지 않습니다.
3. `설치.cmd`를 실행하면 "한글패치 설치" 창이 열리고, Steam 라이브러리에서 찾은 게임 폴더가 "게임 설치 폴더" 칸에 채워집니다. 찾지 못했거나 다른 곳에 설치했다면 **[찾아보기...]**로 폴더를 고르거나, 경로를 붙여 넣거나, 게임 폴더를 창 또는 `설치.cmd` 위에 끌어다 놓습니다. 폴더를 확인하고 **[설치]**를 누릅니다.
4. 게임 언어를 English로 두면 한국어가 나옵니다(언어 표시명이 '한국어'로 바뀝니다). 두 편은 ZIP이 따로 있으니 가진 게임에 맞는 것을 받으세요.

되돌리려면 `원상복구.cmd`를 실행해 창의 **[원상복구]**를 누릅니다. 설치 상태는 `상태확인.cmd`를 실행해 **[상태 확인]**을 눌러 볼 수 있습니다. 설치 창은 레지스트리를 읽거나 쓰지 않습니다. Steam 업데이트 전에는 먼저 원상복구하세요. 게임 버전이 달라 설치가 멈추면 패치도 새 버전이 필요합니다.

## 알려진 제한

- 곡명, 이탈리아어 암호 문구, 크레딧의 제작진 이름, 일부러 엉망으로 쓴 채팅 문구, 타이틀 로고는 원문을 유지합니다.
- Steam 도전 과제 이름은 Steam 클라이언트가 표시하므로 바뀌지 않습니다.

## 설치기 구조

ZIP에는 게임 데이터가 들어 있지 않습니다. `data.zip`에는 바뀌는 파일마다 원본 대비 차분(B4K1 형식)과 SHA-256 목록(`manifest.json`)만 있습니다.

- `patch.ps1 -Mode Install`: 원본 SHA-256을 확인하고 임시 파일로 한글 파일을 만든 뒤, 해시가 맞을 때만 원본을 `_ko_patch_backup`에 보관하고 교체합니다. 버전이 다른 파일이 하나라도 있으면 아무것도 바꾸지 않습니다.
- `patch.ps1 -Mode Restore`: 백업을 되돌리고 패치가 추가한 파일만 지웁니다.
- `patch.ps1 -Mode Check`: 상태만 보여 줍니다.
- `tools/kpkg.py`: 원본 폴더와 패치 결과 폴더에서 `data.zip`을 만드는 도구입니다.

설치기는 Windows 기본 PowerShell 5.1만 사용합니다.

## 라이선스

한글 글꼴은 Noto 글꼴(SIL Open Font License 1.1)을 씁니다. 비공식 팬 번역이며, 원작의 모든 권리는 원 저작권자에게 있습니다.

오류는 [Issues](https://github.com/m4k2g1p9-coder/vtm-new-york-korean-patch/issues)로 알려 주세요.
