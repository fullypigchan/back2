# 🌐 GlobalGates — Back-End

수출입 기업·바이어·무역 전문가를 연결하는 **B2B 무역 네트워킹 플랫폼** GlobalGates의 Spring Boot 서버입니다.

> 팀 레포 [gb-globalgates/back](https://github.com/gb-globalgates/back)의 fork입니다. 현재 운영 중인 배포본은 [aws-globalgates/globalgates-aws](https://github.com/aws-globalgates/globalgates-aws)에 있습니다.

| | |
| --- | --- |
| **Live Demo** | https://www.globalgates.ai.kr |
| **체험 계정** | 포트폴리오(노션)에 안내 |
| **유형** | 팀 프로젝트 · 백엔드 담당 (코리아IT 아카데미 파이널 프로젝트) |
| **담당** | 뉴스 · 커뮤니티 · 북마크 · 실시간 채팅 · AI 회의 어시스턴트 |

## 📊 내 기여

- 팀 레포 커밋 114개 · 병합 PR 148개 중 **43개**
- 대표 PR: [#50 실시간 채팅](https://github.com/gb-globalgates/back/pull/50) · [#59 채팅 차단](https://github.com/gb-globalgates/back/pull/59) · [#99 AI 회의 어시스턴트(video_ai)](https://github.com/gb-globalgates/back/pull/99) · [#19 뉴스 · 북마크](https://github.com/gb-globalgates/back/pull/19) · [#91 QA + 캐시(@Cacheable) 적용](https://github.com/gb-globalgates/back/pull/91) · [#130 로그인 · 가입 반응형](https://github.com/gb-globalgates/back/pull/130)
- 전체 목록: [내가 올린 PR](https://github.com/gb-globalgates/back/pulls?q=is%3Apr+author%3Afullypigchan+is%3Amerged) · [내 커밋](https://github.com/gb-globalgates/back/commits?author=fullypigchan)

## 🛠️ Tech Stack

- **Backend** — Java 17, Spring Boot 3.5, Spring Security(JWT 쿠키), OAuth2 (Google · Naver · Kakao · Facebook)
- **Persistence** — MyBatis, PostgreSQL, Redis(`@Cacheable`)
- **Realtime** — WebSocket(STOMP/SockJS), RabbitMQ
- **Infra** — AWS EC2 × 2, S3, Route 53, Nginx 로드밸런싱, Docker, GitHub Actions

## ⚙️ 담당 구현

| 도메인 | 구현 내용 |
| --- | --- |
| 뉴스 · 커뮤니티 · 북마크 | MyBatis 동적 쿼리, Redis 캐싱, 해시태그·파일 S3 업로드, 북마크 폴더 |
| 실시간 채팅 | STOMP + RabbitMQ fanout으로 서버 2대 간 메시지 동기화, 읽음 처리, 반응 |
| AI 회의 어시스턴트 | FastAPI(RAG) 서버 연동 프록시, `INTERNAL_AI_TOKEN` 내부 인증, 회의 세션 요약 조회 |

## 🏗️ Architecture

```
Client ─▶ Route 53 ─▶ Nginx (Spring1, least_conn / WebSocket ip_hash)
                         ├─▶ Spring Boot (Spring1) ─┐
                         └─▶ Spring Boot (Spring2) ─┴─▶ PostgreSQL · Redis · RabbitMQ (Spring1, Docker)
                                                        S3 (EC2 IAM Role)
```

Controller → Service → DAO → Mapper(XML) 계층으로 나누고, 화면 요청은 DTO, DB 매핑은 VO로 분리했습니다.

## 🔗 Related

- AI 서버(욕설 필터 · 커뮤니티 추천 · 광고 회귀 · 회의 RAG): [globalgates-ai-contents](https://github.com/fullypigchan/globalgates-ai-contents)
- 배포 · 인프라: [globalgates-aws](https://github.com/fullypigchan/globalgates-aws)
