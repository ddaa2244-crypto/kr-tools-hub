# 생활도구함 — 무료 계산기·체크리스트 31선

가입·설치 없이 브라우저에서 바로 쓰는 한국어 무료 도구 모음입니다. 정적 HTML/CSS/JS만으로 동작하며, 입력값을 서버로 보내지 않습니다.

- 허브: https://ddaa2244-crypto.github.io/kr-tools-hub/
- 운영: GitHub Pages (main 브랜치 루트)

## 지금 바로 쓸 수 있는 도구 (16종)

| 도구 | 경로 | 기준 |
|---|---|---|
| 쿠팡 판매가·마진 계산기 | `/coupang-margin-calculator/` | 판매수수료율·결제수수료 폐지(2026-12-15)·로켓그로스 최저가(2027-01-31까지) |
| 부가세 계산기 | `/vat-calculator/` | 부가가치세법 현행(2026-01-02 시행), 간이과세·신고 일정 |
| 연봉 실수령액 계산기 | `/salary-after-tax-calculator/` | 2026년 4대보험 요율, 국세청 근로소득 간이세액표(2026-02-27 개정) |
| 프리랜서 계약서 체크리스트 | `/freelance-contract-checklist/` | 12개 조항 점검, 계약서 초안 생성·인쇄 |
| 임대차 갱신·통지·신고 타임라인 | `/lease-renewal-notice-deadline/` | 주택임대차보호법 현행(2026-01-02 시행), 2027년 공휴일 보정 |
| 암호화·복호화 인코딩 변환기 | `/crypto-encoder/` | AES·ChaCha20·RSA·Base64·JWT·해시 · 100% 브라우저 로컬 처리 |
| 종합소득세 계산기 | `/income-tax-calculator/` | 2026년 귀속 세율 · 2025년 귀속 경비율(국세청 고시 제2026-14호) 3방식 비교 |
| 퇴직금 계산기 | `/severance-pay-calculator/` | 평균임금·통상임금 비교, 지급기한 14일, 지연이자 연 20% |
| 주휴수당 계산기 | `/weekly-holiday-pay-calculator/` | 2026 최저시급 10,320원·2027 10,700원, 4주 평균 15시간 판정 |
| 이미지 용량 줄이기 | `/image-compressor/` | 목표 KB 맞춤 압축(Canvas), 업로드 없음 |
| CSV 한글 깨짐 변환 | `/csv-encoding-converter/` | EUC-KR(CP949)↔UTF-8(BOM·무BOM) 로컬 변환 |
| HEIC → JPG 변환기 | `/heic-to-jpg-converter/` | 아이폰 HEIC 사진을 브라우저에서 JPG로, 미지원 브라우저는 정직 안내 |
| 증명사진 규격·용량 변환기 | `/id-photo-resizer/` | 여권 413×531·500KB, 이력서 354×472·200KB 등 접수처별 프리셋 |
| 평수 계산기 | `/pyeong-calculator/` | 1평=400/121㎡, 전용률·평당가 계산 |
| 연차 발생일수 계산기 | `/annual-leave-calculator/` | 입사일 기준·회계연도 기준 발생일수 비교(최대 25일) |
| 이직 연봉 비교·인상률 계산기 | `/salary-increase-calculator/` | 퇴직금 포함 여부·총보상·실수령 차이 비교 |

나머지 15개(손익분기점·상가 임대차·유튜브 수익·쇼츠 세이프존·SRT 자막·썸네일 가독성·텔레프롬프터·이사 신고·이모티콘 정산·실업급여 감액·와디즈·텀블벅·퇴직금 중간정산·하도급 지연이자·어린이집 환불·여권 유효기간)은 허브에 '오픈 예정'으로 표시되어 있습니다.

## 구조

- `index.html` — 허브 대문 (31개 카탈로그, 검색·분류 필터)
- `assets/style.css` — 허브·기존 도구 공용 스타일 / `assets/style-batch1.css` — 세금·변환 도구 5종 전용 스타일
- `<slug>/index.html` — 도구 페이지 (클라이언트 JS 계산)
- `salary-after-tax-calculator/tax-table-2026.js` — 2026년 근로소득 간이세액표 조회 데이터 (소득세법 시행령 별표 2)
- `sitemap.xml`, `robots.txt`, `favicon.svg`

## 기준일

요율·법령 기준일: 2026-12-23. 세율·보험료율·플랫폼 수수료·법령은 바뀔 수 있으므로 정기적으로 공식 기관 안내와 대조해 갱신해야 합니다. 모든 계산 결과는 참고용이며 세무·법률·노무 자문이 아닙니다. GA4 측정 ID: `G-HRHTVW77CN`(전 페이지 순정 gtag).
