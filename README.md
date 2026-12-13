# MAINEW — 다국어 QR 메뉴판

외국인 손님이 자기 언어로 읽는 사진 QR 메뉴판. 7개 언어(한국어 · English · 中文 · 日本語 · Français · Español · Deutsch), 메뉴별 사진, 4단계 매운맛 표시, 알레르기 정보, 직원에게 보여주는 주문 확인 카드.

## 배포 주소

- 포트폴리오(제작 매장 목록): https://marrono.github.io/mainew/
- 온기한상 데모: https://marrono.github.io/mainew/ongi-hansang/

## 구조

```
index.html                 제작 매장 디렉토리 (검색·카테고리 필터·목록) + 패키지 안내·숨고 문의
cover.jpg                  매장 썸네일 (900px, 105KB)
ongi-hansang/
  index.html               온기한상 데모 메뉴판 (단일 HTML, 외부 의존 없음)
  photos/kr-0*.webp        메뉴 사진 8장 (900px WebP, 장당 80~240KB)
.nojekyll                  Jekyll 빌드 생략
```

## 운영 메모

- 호스팅: GitHub Pages, `main` 브랜치 루트. 빌드 과정이 없어 HTML 수정 → push → 1분 내 반영.
- 새 매장을 추가할 때: ① `새매장명/index.html` 과 사진 폴더를 넣고 ② 루트 `index.html` 의 `STORES` 배열에 한 줄 추가합니다(목록·검색·필터에 자동 반영). 주소는 `https://marrono.github.io/mainew/새매장명/`.
- `STORES` 의 `client` 값은 개인정보 보호를 위해 닉네임·마스킹 표기(`김○○`, `@handle`)를 쓰고, 실제 이름·연락처는 넣지 않습니다.
- 카테고리 코드는 `korean` / `cafe` / `etc` 이며, 필터 버튼은 `CATEGORIES` 배열에서 관리합니다.
- 모든 경로는 상대 경로입니다. 폴더째 옮겨도 그대로 동작합니다.
- 메뉴판 페이지는 다크 모드, 모바일 세이프 에어리어, Lazy 로딩을 지원합니다.
- 메뉴 사진은 900px WebP(장당 80~240KB, 총 1.1MB)입니다. 원본 JPG는 `../kmong-multilingual-menu/src/photos/`에 있으며, 재변환은 Pillow로 폭 900px → WebP quality 84~86 일괄 처리하면 같은 결과가 나옵니다.
