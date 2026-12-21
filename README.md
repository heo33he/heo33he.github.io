# heo33he.github.io — 삼삼인사이트

허장행(닉네임 삼삼)이 운영하는 9개 채널(블로그 8곳과 이 허브)을 주제별로 정리한 공개 허브입니다.
GitHub Pages로 서비스되며, 주소는 https://heo33he.github.io/ 입니다.

## 채널 9곳 (2026-12-19 기준)

| 채널 | 주제 | 주소 |
|---|---|---|
| 삼삼한 경제 저장소 | 경제 · 부동산 | https://blog.naver.com/her33he |
| 오늘도 한 푼 줍는 삼삼이의 실전일지 | 일상 · 용돈 · 주식 | https://heo33he.tistory.com/ |
| 모르면 손해, 삼삼한 혜택구조대 | 생활 · 정책 | https://lifeoninformation.tistory.com/ |
| 잠자는 동안 배당 들어오는 삼삼주식 | 주식 · 투자 | https://divistock.tistory.com/ |
| 하루 5분, 삼삼한 부업연구소 | 용돈 · 부업 | https://33han.blogspot.com/ |
| 다 비교해주는 삼삼 살림단 | 생활 · 건강 · 절약 | https://33lifeinfo.blogspot.com/ |
| 돈이 붙는 생각, 삼삼머니 노트 | 재테크 · 마인드 | https://33mindmoney.blogspot.com/ |
| 33인사이트 | 경제 · 부동산 · 부업 · 생활 인사이트 | https://33insight.pages.dev/ |
| 삼삼인사이트 | 허브 · 글 아카이브 | https://heo33he.github.io/ |

## 파일 구성

- `index.html` — 허브 홈 (요약, 채널 9곳, 주제별 링크, 블로그 글 목록, FAQ, JSON-LD)
- `posts/index.html` — 블로그 글 목록
- `posts/*.html` — 운영자 글 아카이브 (BlogPosting·FAQ JSON-LD)
- `about.html` — 사이트 소개 (AdSense 필수 페이지)
- `contact.html` — 문의 (heo33he@gmail.com)
- `privacy.html` — 개인정보처리방침 (쿠키·제3자 광고 고지)
- `about/index.html` — 운영자 소개 (E-E-A-T, ProfilePage)
- `style.css` — 블로그 글·소개·문의·방침 공용 스타일 (모바일 반응형)
- `robots.txt` — 검색엔진·AI 크롤러 허용, 사이트맵 위치
- `sitemap.xml` — 페이지 목록
- `llms.txt` — AI 어시스턴트용 사이트 요약
- `SEO-GEO-GUIDE.md` — 글 작성·SEO/GEO/CTR 체크리스트
- `assets/og.png` — 공유 미리보기 이미지
- `.nojekyll` — Jekyll 처리 비활성화 (정적 파일 그대로 서비스)

## 수정 방법

1. 파일을 고친다 (채널을 추가하면 `index.html`의 표·카드·`ItemList`, `llms.txt`, `sitemap.xml`을 함께).
2. `dateModified` 와 푸터의 "최종 업데이트" 날짜를 바꾼다.
3. `git commit && git push` — GitHub Pages가 1분 안에 반영한다.
