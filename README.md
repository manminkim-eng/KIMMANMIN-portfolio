# 김만민 건축사 포트폴리오

- 주소: https://manminkim-eng.github.io/KIMMANMIN-portfolio/
- 판: Ver 1.1.10 · 2026-12-25 (화면 하단 표기와 같게 관리)
- 형태: 정적 단일 `index.html`(빌드 없음, GitHub Pages `main` 루트)
- 저작권: `LICENSE` 참고(모든 권리 보유)

## 구성

```
index.html      본문 · 스타일 · 스크립트 한 파일
images/         프로젝트 사진 · 갤러리 그림
featured/       대표 프로젝트 · 프로필 그림
assets/         advisory(위촉) · licenses(자격증) · profile 그림
og-card.jpg     링크 미리보기 그림(1200×630)
```

## 화면 구역

`#home` · `#profile` · `#expertise` · `#gallery` · `#featured` · `#committee`

## 운영 규칙

- 경력 기간(○년 ○개월)은 홈페이지(manminkim-eng.github.io/KIMMANMIN)와 같은 자동 계산식을 쓴다(`BASE_DAYS` · `BASE_DATE`). 값을 바꿀 때는 홈페이지 · CM·VE 아카이브와 함께 바꾼다.
- 개인 증명서 원본(주소 · 발급번호 등이 든 경력증명서)은 공개 저장소에 올리지 않는다(2026-12-05 삭제). 화면의 「경력증명서 열람」 단추는 개인정보를 가린 공개용 사본 `assets/certificates/cert-*-public.pdf`(그림만 든 PDF, 2026-12-05)를 연다. 원본은 Z: `07.MANMIN포폴\portfolio_final\assets\certificates`에만 둔다.
- 인쇄: 스크롤 애니메이션(`.reveal`)은 인쇄 때 모두 보이게, 고정 머리(`.nav`)는 첫 쪽에만 나오게 되어 있다.
- 판을 올리면 하단 판 표기 2곳(`Portfolio Ver` · `mm-arc-ver`)과 이 파일을 함께 고친다.
