# 생활금융 계산기 (money-calc)

2027년 생활금융·지원금·절세 계산기 8종을 한 곳에 모은 정적 사이트입니다. 기준일: **2026-12-27**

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

## 구성

- `index.html` — 청년미래적금 계산기 (사이트 홈)
- `median-income/index.html`, `us-stock-tax/index.html`, `card-deduction/index.html` — 1차 3종
- `salary/index.html`, `weekly-allowance/index.html`, `severance-unemployment/index.html`, `eitc/index.html` — 2차 4종
- `sitemap.xml`, `robots.txt`, `.nojekyll`
- `LINK_REGISTRY.md` — 계산기 ↔ 티스토리 블로그 1호·2호 연동 단일 기준(레지스트리). 새 글·새 계산기를 연결할 때 이 문서를 먼저 갱신합니다.

서버·빌드 없이 파일만 그대로 GitHub Pages(`gh-pages` 브랜치 루트)로 서빙됩니다. 라이브 반영은 `git push origin main main:gh-pages`.
계산 결과는 공개 자료를 바탕으로 한 참고용이며, 공식 기관 안내가 아닙니다.

© 2026 챙겨받는 지원금 가이드 · 서학개미 미국증시 데일리
