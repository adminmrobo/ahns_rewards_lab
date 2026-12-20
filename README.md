# 수상작 연구실 (ahns_rewards_lab)

**수상한 결과물을 한 편씩, 연구실 식구들과 다시 실험한다** — (주)M-Robo가 해커톤·공모전·경진대회에서 상을 받은 작품을 박사 · 조수 하루 · 초파리 연구원 · 주판봇과 움직이는 실험으로 다시 풀어 본 해설 모음입니다.

▶ 목록: https://adminmrobo.github.io/ahns_rewards_lab/
▶ 포트폴리오: https://www.ahnboat.xyz/#/portfolio

## 폴더 규칙

새 수상작이 생길 때마다 `NN_영문이름/` 폴더를 다음 번호로 하나씩 추가합니다. 앞선 폴더는 바꾸지 않습니다. 번호는 수상한 순서입니다.

```
ahns_rewards_lab/
├─ index.html                    ← 수상작 목록
├─ 01_gyeonggi_bigdata/          ← 한 수상작 = 한 폴더
│   ├─ index.html                (연구실 해설, 지식 색인·꾸러미 포함)
│   └─ assets/cover · assets/og  (표지·공유 그림)
├─ 02_smartgrid_security/
└─ …
```

## 수상작

| 번호 | 수상 | 주최·상 이름 | 연구실 | 다루는 것 |
|---|---|---|---|---|
| 01 | 2016.10 경기도 빅데이터 스타트업 비즈니스 부문 수상 | 경기도 | [믿을 수 있고, 쉽고, 빠르고, 무료로](https://adminmrobo.github.io/ahns_rewards_lab/01_gyeonggi_bigdata/) | 두 가지 정보, 수집·정제·분석, Market-Bot(점유율·HHI), 시장 깔때기 |
| 02 | 2016.11 스마트그리드 해커톤 장려상 | 한국정보화진흥원 원장상 | [보안은 '공부'가 아니라 '점수'로](https://adminmrobo.github.io/ahns_rewards_lab/02_smartgrid_security/) | 사용자 쪽 접점, 보안 점수 체크리스트, 기대손실과 감면 |
| 03 | 2016.11 핀테크 금융API 해커톤 장려상 | 한국인터넷진흥원 원장상 | [개미에게 필요한 건 종목이 아니라 원칙](https://adminmrobo.github.io/ahns_rewards_lab/03_fintech_api/) | 분산, 로봇 기사와 실적 놀람, 세 가지 투자 원칙, 매출식 |
| 04 | 2016.11 생생임산물 가격정보 활용 아이디어 공모전 | 한국임업진흥원 원장상 | [밤값이 뛰면 농가 휴대폰이 먼저 운다](https://adminmrobo.github.io/ahns_rewards_lab/04_treebot_forest_price/) | 첫 화면 차트, 이동평균 알림, 검색어 시차 상관 |
| 05 | 2018.07 공공성 기반 지식재산 서비스 공모전 우수상 | 서울시립대 총장상 | [그 특허, 정말 등록됐나요?](https://adminmrobo.github.io/ahns_rewards_lab/05_uos_ip_service/) | 특허 소식의 기댓값, Fact-Check(자카드), 누적 초과수익률, 사과 봇 MVP |
| 06 | 2021.11 제3회 빅데이터·인공지능 스타트업 특별상 | 한국가스공사 | [차가운 LNG, 새는 김을 언제 다시 얼릴까](https://adminmrobo.github.io/ahns_rewards_lab/06_kogas_bigdata_ai/) | 가격 시나리오, 비용 함수의 꼭짓점, 성수기·비수기 최적화 |
| 07 | 2023.12 AI허브 안심존 데이터 활용 경진대회 우수상 | 한국지능정보사회진흥원 | [일하는 예순, 허리뼈가 먼저 말한다](https://adminmrobo.github.io/ahns_rewards_lab/07_aihub_bone_guard/) | 작업 환경별 위험 단계, 근접 이웃 분류, 혼동 행렬과 기준선, 좌표 임계점 (진단 도구 아님) |

## 원칙

- 당시 발표 자료·신청서를 교육용으로 다시 구성했습니다. 연락처·주소·팀원 개인정보와 내부 수치는 싣지 않습니다.
- 실험 그림의 숫자는 노란 도장 "설명용 모형"이 붙은 예시값입니다. 실제 값은 각 페이지 바닥글에 따로 밝혔습니다.
- 투자 관련 내용은 교육용이며 투자 권유가 아닙니다.
- 표지 8장(01~07·목록)과 장면 14장(편마다 단계 위 1장·아웃트로 1장)은 GPT 이미지 API로 받은 16비트 픽셀아트입니다(2026-12-20). 다시 받을 때는 `IMAGE_PROMPTS.md`와 같은 이름(`assets/cover/cover_01.webp` 1600×900, `assets/scene/sc_NN_*.webp` 1200×800)으로 바꿔 넣습니다.

## 만든 사람

글 · 안상선 ((주)M-Robo 대표) · https://www.ahnboat.xyz · https://www.m-robo.com
캐릭터 그림: 연구실 캐릭터 팩(fruitfly-lab-expressions)
