✍️Tech Stacks
---
<img src="https://img.shields.io/badge/java-007396?style=for-the-badge&logo=OpenJDK&logoColor=white"> <img src="https://img.shields.io/badge/springboot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white"> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=PostgreSQL&logoColor=white"> <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=MySQL&logoColor=white"> <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=Redis&logoColor=white"> 

⚙️ Projects
---
1. **[DOCKin](https://github.com/DOCKin-project/DOCKin-backend)**(2025.09 ~2026.12)
![System Architecture](./picture/dokcin.jpg)
- 개요: 조선소 근로자를 위한 모바일 앱으로, AI 음성 인식, 다국어 번역, 안전 및 근태 관리 기능을 제공
- <img src="https://img.shields.io/badge/java-007396?style=for-the-badge&logo=OpenJDK&logoColor=white"> <img src="https://img.shields.io/badge/springboot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white"> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=PostgreSQL&logoColor=white"> <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=Redis&logoColor=white"> 
- 다국어 임베딩으로 작업일지 교차언어 검색(RAG) 구현. 베트남어로 질문해도 한국어 작업일지를 찾을 수 있도록 구성
- 권한을 검색 전에 적용해, 볼 수 없는 문서가 결과 자리를 차지하거나 존재가 드러나는 문제 방지. 이때 HNSW 인덱스가 5건 요청에 1건만 반환하는 현상을 EXPLAIN으로 확인하고, iterative_scan을 적용해 recall@5를 0.46에서 0.97로 개선(볼 수 있는 문서가 전체의 약 5%인 조건)
- 출근 중복은 Redis 분산 락과 DB 유니크 제약으로, 연차 중복 차감은 비관적 락으로 방지. 같은 휴가 신청을 동시에 승인하면 연차가 두 번 차감되던 문제도 재현 테스트를 만들어 수정
- 10만 건 벡터 검색에 4,059ms가 걸리는 원인을 EXPLAIN으로 분석. 벡터 조회 시간의 81%가 DB 연산이 아닌 애플리케이션으로의 전송에 쓰이는 것을 확인하고, 인덱스 없이 유사도 계산만 DB로 옮겨 57ms로 단축
- batch_size=100을 설정했는데도 INSERT가 10,000번 발생하는 원인을 추적. IDENTITY 전략에서는 배치 INSERT가 동작하지 않는 것을 확인하고, SEQUENCE 전략으로 변경해 키 조회를 200회로 줄이고 배치 처리 적용
- 컨테이너 CPU 상한을 걸면 색인이 빨라질 것이라는 가설을 직접 비교해 반증. 상한을 걸었을 때 문서당 색인 시간이 521ms에서 611ms로 17% 늘어난 것을 확인하고, 상한은 속도가 아닌 다른 컨테이너 보호 목적으로만 유지

2. **[shadowfit](https://github.com/Shadowfit/backend)**(2026.03 ~2026.11) 
![System Architecture](./picture/shadowfit.jpg)
- 개요: AI를 활용해 개인의 운동을 분석하고 관리하는 맞춤형 피트니스 앱
- <img src="https://img.shields.io/badge/java-007396?style=for-the-badge&logo=OpenJDK&logoColor=white"> <img src="https://img.shields.io/badge/springboot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white"> <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=MySQL&logoColor=white">
- 실시간 관절 데이터 적재 파이프라인 구축. gRPC로 모아 받은 데이터를 묶어서 INSERT하도록 변경해 처리량 99% 증가, p99 지연 37% 감소. 이후 5프레임 중 1개만 저장하도록 줄여 초당 요청 처리량을 222건에서 914건으로 개선
- 리포트 계산에 쓰지 않는 JSON 컬럼을 조회에서 제외해 1억 행 기준 세션당 DB 전송량 98.7% 감소. 월별 파티셔닝을 적용해 오래된 데이터 약 800만 행의 삭제 시간을 18.6분에서 1.8초로 단축
- 같은 날 두 세션이 동시에 끝나면 누적 운동 시간이 덮어써지는 lost update 재현. 원자적 UPDATE, 비관적 락, 낙관적 락을 비교한 뒤 upsert 한 문장으로 누적해 해결
- 운동 시작을 동시에 두 번 요청하면 활성 세션이 2개 생기는 문제 수정. 회원 행을 잠가도 REPEATABLE READ의 이전 스냅숏을 읽는 것이 원인임을 확인하고, 활성 세션을 FOR SHARE로 읽도록 변경해 실제 MySQL 테스트로 검증
- 서킷브레이커가 AI 워커 3개의 실패율을 하나로 합산하던 문제 수정. ① 워커 하나가 멈춰도 실패율이 희석돼 서킷이 열리지 않는 경우 ② 한 워커에 요청이 몰리면 정상 워커까지 차단되는 경우를 JUnit으로 재현하고, 워커별로 서킷을 분리
- 데이터 재전송 때 생기는 데드락의 원인 제거. 재시도 지연이 p99 3.99초로 gRPC 제한 시간 5초에 근접한 것을 측정한 뒤, 중복 키 INSERT가 파티션 끝을 잠그는 것이 원인임을 찾아 격리 수준을 READ COMMITTED로 변경. 동시 부하 시험에서 데드락 발생률 45.9%에서 0%로 감소
- 쓰기 성능이 더 이상 개선되지 않는 원인을 커넥션 풀, 커밋 시 fsync, 부하 분산 순으로 추적. fsync 병목은 부하가 한 세션에 몰릴 때만 나타나는 것을 확인. 부하를 10개 세션으로 나누자 락 대기가 29,999건에서 40건으로 줄고 처리량은 초당 267건에서 1,013건으로 증가

⚙️ Open Source Contribution
---
- spring-projects/spring-ai #5297 - Elasticsearch IN/NIN 연산자 괄호 오류 수정 <a href="https://github.com/spring-projects/spring-ai/pull/5316#event-22560471170"><img src="https://img.shields.io/badge/PR-Resolved-success?style=flat-square&logo=github"></a>

- spring-projects/spring-security #18543 - AuthoritiesAuthorizationManager NPE 발생 오류 수정 <a href="https://github.com/spring-projects/spring-security/pull/18544"><img src="https://img.shields.io/badge/PR-Merged-success?style=flat-square&logo=github"></a>


🎨 Activities
---

|Type| Contents | 내용 | Date |
| :---| :--- | :--- | :--- |
| 해커톤| 2025 k조선 해커톤| 산업통상자원부장관상 | '25. 09. 08. ~ '25. 11. 22. |
| 학술대회 | ACK 2026 Best Paper Award| 문서 AI 추출값의 근거 검증을 위한 저장 계층 파생 규칙 기법, Korea Information Processing Society ACK 최우수논문상 | '26. 11. 06. |



📝 Certificate
---
|Content| Date |
| :---|:--- |
|Adsp| '25.03. |
|정보처리기사| '26.09. |
|sqld| '26.12. |







