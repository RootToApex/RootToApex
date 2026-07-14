# 이중현 (Lee JungHyun)

동작하는 결과로 증명하는 백엔드 개발자입니다.
여러 팀 프로젝트에서 상품·검색, 쿠폰 등 도메인을 맡아 동시성 제어·캐싱·검색 최적화를 직접 적용하며 익혔습니다.
AI 코딩 도구는 머지·강제 푸시 같은 위험 동작을 훅과 승인 게이트로 막아두고 통제 범위 안에서 사용합니다.

## 대표 프로젝트

### 🛒 [OneStop — 쿠팡형 커머스 플랫폼](https://github.com/one-stop-project/one-stop-backend)

5인 팀 백엔드 · 2026.05 ~ 2026.06 · 상품·카테고리·검색·인기집계 도메인 담당

- 한글 상품 검색을 ngram FULLTEXT + QueryDSL 동적 쿼리로 구현
- 조회수 집계에서 Peek-then-Ack로 데이터 유실 방지
- 인기 상품 랭킹과 노출 정합성 확보 (Redis ZSET + DB 폴백)
- 재고 동시 변경의 lost update를 비관적 락으로 방지
- 상품 이미지 동시 수정을 낙관적 락(버전 강제 증가)으로 직렬화
- 상품 목록 캐싱과 N+1 해소 (옵션 조회 쿼리 N개에서 1개로)

### ☕ [coffee-project — 고성능 커피 주문 시스템](https://github.com/RootToApex/coffee-project)

개인 · 캠프 기술 과제 (2026.05, 6일) · 전체 설계·구현

- 포인트 차감을 DB 조건부 UPDATE로 원자적 처리
- 인기 메뉴 집계를 Kafka 이벤트 기반 Redis ZSET 비동기 집계로 전환
- 트랜잭션 커밋 이후(AFTER_COMMIT) 이벤트 발행으로 집계 오염 방지
- 이벤트 자기완결적 ERD 설계 (FK 미사용·주문 시점 가격 스냅샷)

### 🎟️ [일없슈 — 농산물 이커머스](https://github.com/Agricultural-E-commerce-Platform/Agricultural-E-commerce-Platform)

4인 팀 백엔드 · 2026.04 · 쿠폰 도메인 담당 · 팀 공용 분산 락 인프라 구축 참여

- 선착순 쿠폰의 중복·초과 발급을 분산 락 + DB 조건부 UPDATE 이중 방어로 차단
- Redis 분산 락 핵심 로직 직접 구현 (Lua 원자 해제 + UUID 소유권 검증)
- 150명 동시 요청 통합 테스트로 정합성 수치 검증
- 쿠폰 수명 주기 자동화와 발급 서비스 분리

## 기술 스택

![Java](https://img.shields.io/badge/Java%2017-007396?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot 3](https://img.shields.io/badge/Spring%20Boot%203-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring%20Data%20JPA-6DB33F?style=flat-square&logo=spring&logoColor=white)
![QueryDSL](https://img.shields.io/badge/QueryDSL-0769AD?style=flat-square)
![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![AWS S3](https://img.shields.io/badge/AWS%20S3-569A31?style=flat-square&logo=amazons3&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

## 연락처

📧 leejunghyun1019@gmail.com
