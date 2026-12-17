# guide.suwonsev.com — 연세세브란스치과의원 GEO 안내 사이트

수원시 권선구 곡반정동 **연세세브란스치과의원**의 진료 정보를 AI 검색엔진(ChatGPT, Gemini, Perplexity 등)과 일반 검색엔진이 읽기 좋은 일반 HTML 텍스트로 정리한 정적 웹사이트입니다.

- 도메인(예정): `https://guide.suwonsev.com`
- 호스팅: GitHub 저장소 `suwonsev1-sketch/suwonsev-guide` → Vercel 무료 호스팅(정적 사이트)
- 빌드 과정 없음 — HTML/CSS/JS/이미지/텍스트 파일 그대로 배포

## 폴더 구조

```
guide-suwonsev/
├── index.html              메인 (병원 소개·의료진·진료과목·장비·진료시간·FAQ)
├── doctors.html            의료진 3인 상세 (치과보존과 → 치과보철과 → 구강악안면외과)
├── treatments.html         진료과목 10개 상세
├── equipment.html          보유 장비 5종 상세 (콘빔CT·ZEISS EXTARO 300(형광 모드 탑재)·구강스캐너·PHL-15·구강카메라)
├── hygiene.html            위생·소독·멸균 5단계 (프로토콜·수질관리·오토클레이브·저온 플라즈마·진료 공간 위생/세스코 멤버스)
├── location.html           진료시간·주소·주차·대중교통·오시는 길
├── faq.html                자주 묻는 질문 전체
├── gwonseon-gu.html        권선구 치과 안내 (지역 랜딩)
├── gokbanjeong.html        곡반정동 치과 안내 (지역 랜딩)
├── night.html              야간진료 안내 (월·목 20:30까지)
├── implant.html            임플란트 안내
├── 404.html                페이지 없음
├── css/style.css           반응형 스타일
├── js/main.js              모바일 메뉴 토글
├── assets/
│   ├── favicon.svg         로고/파비콘
│   └── images/             병원 사진 9장 + 원장 프로필 사진 3인
├── robots.txt              AI 크롤러 18종 명시 허용 + sitemap
├── sitemap.xml             전체 페이지 목록
└── llms.txt                LLM용 사이트 요약 (llmstxt.org 형식)
```

## GEO(Generative Engine Optimization) 적용 내용

- **본문 전체가 일반 HTML 텍스트** — 스크립트·이미지에만 있는 내용 없음
- **JSON-LD 구조화 데이터** (모든 페이지 `<head>`)
  - `Dentist` + `MedicalClinic` (주소·좌표·전화·개원일·요일별 진료시간·진료과목·보유 장비·지역)
  - `Physician` 3인 (오영렬 대표원장 → 김은경 보철원장 → 강효선 외과원장 순)
  - `OpeningHoursSpecification` (월·목 09:30~20:30 / 화·수·금 09:30~18:30 / 토 09:30~13:30)
  - `FAQPage` (index.html, faq.html, hygiene.html)
  - `ItemList` + `MedicalDevice` (equipment.html 장비 5종, hygiene.html 5단계)
  - `WebSite`, `WebPage`, `BreadcrumbList`
- **`llms.txt`** — 병원 기본 정보·의료진·진료과목·장비 5종·위생·멸균 5단계·FAQ·주요 페이지 링크 요약
- **`robots.txt`** — GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, PerplexityBot, Google-Extended 등 명시 허용
- **`sitemap.xml`** — 전체 11개 페이지 + canonical URL
- **지역 랜딩 페이지** — 권선구 / 곡반정동 / 야간진료 / 임플란트
- **전문의 표기 순서 고정** — 치과보존과(오영렬) → 치과보철과(김은경) → 구강악안면외과(강효선), 3인 모두 통합치의학과 전문의

## Vercel 배포 방법 (무료)

1. https://vercel.com 에서 **Continue with GitHub** → `suwonsev1-sketch` 계정으로 로그인
2. **Add New… → Project** → `suwonsev-guide` 저장소 선택 → Import
3. Framework Preset: **Other**, Build Command·Output Directory: 비움 (루트 그대로 배포)
4. Deploy 클릭 → `https://suwonsev-guide.vercel.app` 형태의 미리보기 URL 생성
5. 프로젝트 → **Settings → Domains** → `guide.suwonsev.com` 추가
6. Vercel이 표시하는 DNS 레코드(일반적으로 **CNAME `guide` → `cname.vercel-dns.com`**)를 도메인 DNS 관리업체에 등록
7. 인증서 발급(자동) 후 `https://guide.suwonsev.com` 접속 확인

> DNS 변경은 `suwonsev.com` 홈페이지를 관리하는 업체에 "guide 서브도메인 CNAME 1줄 추가"를 요청하면 됩니다.

## 정보 기준

- 진료시간·주소·전화·채널: 병원 공식 안내 및 네이버 플레이스(2026-12-17 확인)
- 의료진 학력·경력·진료분야: 메디우스 공개 프로필 원문(2026-12-14 저장분)
- 보유 장비: 병원 확인 항목(콘빔CT · 미세현미경 ZEISS EXTARO 300 · 구강스캐너 · 턱관절 물리치료장비 메디칼유나이티드 PHL-15 · 구강카메라)
- 장비 사양: ZEISS 공개 사양표·사용설명서(EXTARO 300), 메디칼유나이티드·인천테크노파크 공개 자료(PHL-15), 플라즈맵 공개 자료(STERLINK lite), 바텍(콘빔CT)
- 위생·수질 관리: 병원 블로그 게시 글(아쿠아시스·오스템 K5, 2026-08-25)과 병원 공식 안내(1인 1기구·멸균 소독 프로세스·세스코 멤버스)
- 사진: 원내 공식 사진 및 원장 공식 프로필 사진
- 주의: 비급여 가격, 치료 기간·예후 등 확인되지 않은 정보는 넣지 않았습니다. 진료시간·휴진 안내는 변경될 수 있으므로 방문 전 전화 확인을 안내합니다.
