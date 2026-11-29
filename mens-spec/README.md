# @mens.spec — 링크 모음 페이지

인스타그램 [@mens.spec](https://www.instagram.com/mens.spec/) 프로필 링크용 단일 페이지.
GitHub Pages: https://fuuckuyooou-sys.github.io/mens-spec/

## 구성

- `index.html` — 페이지 전체(단일 파일, 외부 라이브러리·폰트 없음). 모바일 우선.
- 최상단 고정(sticky) 영역에 쿠팡 파트너스 대가성 문구를 항상 노출한다.
- 회차별 제품 카드: 제품명 · 용량 · 판매가/정가/할인율 · 100mL당 값 · 라벨 문구 · 쿠팡 파트너스 링크.
- 모든 제휴 링크는 `rel="sponsored nofollow noopener"`, `target="_blank"`.

## 새 회차 추가 방법

1. `index.html`에서 `<div class="ep">` 블록을 복사해 회차 제목·확인일을 바꾼다.
2. 카드(`<article class="card">`)를 제품 수만큼 추가한다. 100mL당 값이 낮은 순으로 정렬하고, 최저가 카드에만 `class="card best"`와 배지를 붙인다.
3. 링크는 쿠팡 파트너스에서 만든 단축 링크(`https://link.coupang.com/a/...`)를 그대로 넣는다.
4. 대가성 문구는 지우거나 아래로 내리지 않는다(최상단 고정 유지).
5. `main` 브랜치에 push하면 1~2분 뒤 Pages에 반영된다.

## 가격 표기 원칙

- 가격은 확인 날짜를 함께 적는다(예: `2026.11.29 확인`).
- 100mL(또는 10mL)당 값 = 판매가 ÷ (용량 ÷ 100).
- 쿠팡 판매가 기준이며 쿠폰·행사로 달라질 수 있다는 문구를 `note` 블록에 둔다.
