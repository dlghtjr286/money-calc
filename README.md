# 생활금융 계산기 (money-calc)

2027년 생활금융·지원금·절세 계산기 14종을 한 곳에 모은 정적 사이트입니다. 기준일: **2026-12-27**

| 계산기 | 링크 | 내용 |
|---|---|---|
| 청년미래적금 계산기 | https://dlghtjr286.github.io/money-calc/ | 2027년 정부기여금(6%·15%·25%)·3년 만기 예상 수령액·자격 판정 |
| 기준중위소득 체크기 | https://dlghtjr286.github.io/money-calc/median-income/ | 2027년 기준중위소득·복지 자격 30초 체크 |
| 미국주식 양도세 계산기 | https://dlghtjr286.github.io/money-calc/us-stock-tax/ | 해외주식 양도소득세 250만원 공제·22% 세율 계산 |
| 카드 소득공제 계산기 | https://dlghtjr286.github.io/money-calc/card-deduction/ | 신용·체크카드 사용액별 연말정산 소득공제 계산 |
| 연봉 실수령액 계산기 | https://dlghtjr286.github.io/money-calc/salary/ | 2027년 연봉·월급 실수령액, 4대보험·간이세액표 공제 |
| 주휴수당·알바 급여 계산기 | https://dlghtjr286.github.io/money-calc/weekly-allowance/ | 2027년 최저시급 10,700원·주휴수당·주 15시간 기준 |
| 퇴직금·실업급여 계산기 | https://dlghtjr286.github.io/money-calc/severance-unemployment/ | 퇴직금 평균임금·구직급여 소정급여일수 계산 |
| 근로장려금·자녀장려금 계산기 | https://dlghtjr286.github.io/money-calc/eitc/ | 2027년 근로장려금·자녀장려금 예상액 계산 |
| 연차수당 계산기 | https://dlghtjr286.github.io/money-calc/annual-leave-pay/ | 2027년 통상임금·미사용 연차수당·법정 연차일수 계산 |
| DSR 계산기 | https://dlghtjr286.github.io/money-calc/dsr/ | 2027년 은행 40%·2금융 50%·스트레스 금리 대출 한도 계산 |
| 전세 vs 월세 비교 계산기 | https://dlghtjr286.github.io/money-calc/rent-vs-buy/ | 전세대출 이자·기회비용·월세 세액공제 비교 |
| 예적금 이자 계산기 | https://dlghtjr286.github.io/money-calc/savings/ | 단리·월복리, 일반과세 15.4%·비과세·세금우대 |
| ISA 계산기 | https://dlghtjr286.github.io/money-calc/isa/ | 비과세 200만·400만원, 초과분 9.9% 분리과세 |
| 배당금 계산기 | https://dlghtjr286.github.io/money-calc/dividend/ | 국내 15.4%·미국 원천징수 15%, 배당수익률 |

## 구성

- `index.html` — 청년미래적금 계산기 (사이트 홈)
- `median-income/index.html`, `us-stock-tax/index.html`, `card-deduction/index.html` — 1차 3종
- `salary/index.html`, `weekly-allowance/index.html`, `severance-unemployment/index.html`, `eitc/index.html` — 2차 4종
- `annual-leave-pay/index.html`, `dsr/index.html`, `rent-vs-buy/index.html`, `savings/index.html`, `isa/index.html`, `dividend/index.html` — 3차 6종
- `sitemap.xml`, `robots.txt`, `.nojekyll`
- `LINK_REGISTRY.md` — 계산기 ↔ 티스토리 블로그 1호·2호 연동 단일 기준(레지스트리). 새 글·새 계산기를 연결할 때 이 문서를 먼저 갱신합니다.

서버·빌드 없이 파일만 그대로 GitHub Pages(`gh-pages` 브랜치 루트)로 서빙됩니다. 라이브 반영은 `git push origin main main:gh-pages`.
계산 결과는 공개 자료를 바탕으로 한 참고용이며, 공식 기관 안내가 아닙니다.

© 2026 챙겨받는 지원금 가이드 · 서학개미 미국증시 데일리
