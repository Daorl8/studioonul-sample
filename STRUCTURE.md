# STRUCTURE · studioonul-sample (v0.1 · 원페이지 · Pale Sky Editorial · 스튜디오엘르 구조)

```
studioonul-sample/
├─ index.html                     단일 파일(CSS · JS 인라인) · lang="ko"
├─ wrangler.toml                  name = studioonul-sample → studioonul-sample.lgt3232.workers.dev
├─ .assetsignore                  img/ · _old/ · 문서 · _deploy 배포 제외
├─ on-cormorant-v01.woff2         영문 세리프 정체(Cormorant Garamond 500 · 라틴만)
├─ on-cormorant-italic-v01.woff2  영문 이탤릭(로고 onul · 섹션 제목 · 라벨)
├─ on-pretendard-v01.woff2        본문 · 한글(Pretendard 300–700 · 페이지 글자만)
├─ on-hero-1~4.webp               히어로 크로스페이드(img #2 · #11 · #15 · #51 · 4:5)
├─ on-g01~76.webp                 카드 · 작가 · 갤러리(img 순서대로 · 4:5)
├─ og-onul.jpg · favicon.png
├─ img/                           원본 93장 + _원문.md (배포 제외)
└─ CHANGELOG.md / STRUCTURE.md (레포에 안 올림 · R-38)
```

## 섹션 순서
헤더(+ 모바일 `.snav`) → 히어로(issue 줄 · h1 · 사실 4 · 크로스페이드) → `#shoot`(사진 + 가격 카드 5 · 증명+여권 묶음 · 헤메 한 줄) → `#gallery`(69장 · 16장씩 · 라이트박스) → `#artists`(작가 2) → `#guide`(토글 4) → `#visit`(표 · 지도) → 푸터 + 모바일 `.quick`(카톡 예약 · 전화 · 인스타).

## 카드 · 작가 사진
- 증명 g06 · 여권 g45 · 프로필 g02 · 2인 g03 · 바디 g65 · 작가 카드 g13 · g44(작가 구분 없음). 이 7장은 갤러리에서 뺌.

## 규칙
- 색: 바탕 #F7FAFD · 면 #EAF2F9 · 파스텔 블루 #CFE0F0(글자 X) · 먹 #14202E.
- 세리프 500 명시(R-58) · 가격 · 번호 lining-nums(R-66) · `p:not([class])`(R-62/64) · 헤더 불투명(R-61) · 앵커 112/76(R-60) · `.snav`(R-59) · `is-in`(R-57) · R-25 앵커(R-68) · 모서리 2px.

## 링크
- 카톡 채널 pf.kakao.com/_yExeIX · 전화 010-8210-9036 · 인스타 @studio_onul · @yuna_onul · 메이크업 @celib_daily · 네이버 지도 1733956887
