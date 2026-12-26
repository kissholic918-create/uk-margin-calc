# UK Company 무료 계산기 (uk-margin-calc)

온라인 셀러·직장인·생활 세무/금융 무료 계산기 모음입니다. 별도 설치나 로그인 없이 브라우저에서 바로 쓰며, 입력값은 서버로 전송·저장되지 않습니다.
정적 HTML(빌드 없음)로 **Cloudflare Pages**에 배포됩니다.

- 서비스: https://uk-margin-calc.pages.dev/
- 저장소: https://github.com/kissholic918-create/uk-margin-calc

## 페이지 구성 (정예 30개)

| 카테고리 | 경로 | 페이지 |
|---|---|---|
| 메인 | `/` | `index.html` — 3개 카테고리 모음 |
| ① 온라인 셀러 (8) | `/margin` | 마진 계산기 |
| | `/vat` | 부가세 계산기 (간이·일반 비교) |
| | `/guide-smartstore` | 스마트스토어 수수료 가이드 |
| | `/guide-coupang` | 쿠팡 판매 수수료 가이드 |
| | `/guide-rocket` | 쿠팡 로켓그로스 물류비 |
| | `/guide-roas` | 손익분기 ROAS 계산기 |
| | `/guide-start` | 통신판매업 신고 판정 |
| | `/guide-vat` | 부가세 확정신고 가이드 |
| ② 직장인·급여 (8) | `/salary` | 연봉 실수령액 계산기 |
| | `/four-insurance` | 4대보험료 계산기 |
| | `/weekly-holiday-pay` | 주휴수당 계산기 |
| | `/retirement` | 퇴직금·실업급여 계산기 |
| | `/unemployment-benefit` | 실업급여 계산기 2026 (상한 68,100·하한 66,048원, 120~270일) |
| | `/annual-leave-pay` | 연차수당 계산기 (통상시급 209시간·근속별 발생 연차) |
| | `/freelancer` | 프리랜서 3.3% 환급 계산기 |
| | `/tax-refund-33` | 프리랜서 3.3% 환급 시뮬레이터 (간편) |
| ③ 세금·금융·부동산 (8) | `/yearend-tax` | 연말정산 환급금 계산기 |
| | `/rent-tax-credit` | 월세 세액공제 계산기 (17%·15%, 연 1,000만 원 한도) |
| | `/hometown-tax-2026` | 고향사랑기부 계산기 |
| | `/car-tax` | 자동차세·연납 계산기 |
| | `/dsr-loan-limit` | DSR·대출한도 계산기 |
| | `/loan` | 대출 이자·전월세 전환 계산기 |
| | `/brokerage-fee` | 부동산 중개수수료 계산기 |
| | `/housing-score` | 청약 가점 계산기 |
| 안내 | `/about`, `/privacy`, `/tools-recommend`, `/terms`, `/contact` | 사이트 소개·운영 원칙, 개인정보처리방침, 추천 도구, 이용약관, 문의 |

## 정적 파일

- `404.html` — 없는 주소(정리된 구 페이지 포함)는 이 페이지와 함께 HTTP 404로 응답
- `sitemap.xml`, `sitemap-pages.xml` — 같은 30개 URL 목록으로 동기화 (2026-12-26 갱신, 수정 페이지 `lastmod` 2026-12-26)
- `robots.txt`, `ads.txt`(AdSense `pub-1646680746582409`), `favicon.svg`, `logo.png`, `og-default.png`
- 소유확인 파일(절대 삭제하지 말 것): `google57b3c60fb558070e.html`(Google Search Console), `naver9eaddd566e6916701781750a273fdf5c.html`(네이버 서치어드바이저)

## 고지

- 계산 결과는 입력값과 공개 기준에 따른 참고용 추정입니다. 실제 금액과 기준은 회사·플랫폼 정책에 따라 다를 수 있습니다.
