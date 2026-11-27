안녕하세요.
**Java 기반 백엔드 개발자 양태영**입니다.

환경·IoT·플랫폼 도메인에서 **데이터 중심 백엔드 시스템**을 설계하고 개발해왔으며,
안정성과 확장성을 고려한 아키텍처에 관심이 많습니다.

단순 기능 구현보다는
- **왜 이 구조가 필요한지**
- **트래픽과 데이터가 커졌을 때 어떻게 버틸지**
- **운영 관점에서 어떤 문제가 생길지**

를 함께 고민하는 개발을 지향합니다.

---
## 📌 Projects

| 프로젝트 | 다룬 문제 | 핵심 기술 |
|---|---|---|
| [**alert-manager**](https://github.com/yangtaeyoung93/alert-manager) | 장애 알림 API 응답과 실제 발송을 분리해 응답 지연 제거, 채널 추가에 유연한 구조 | Kafka · Redis · Virtual Thread · Strategy+Factory · Docker Compose |
| [**msa**](https://github.com/yangtaeyoung93/msa) | 주문 도메인을 7개 서비스로 경계 설계, 헥사고날 구조와 도메인 이벤트로 결합도 낮추기 | Hexagonal · Domain Event · ACL(PG 연동) · Kafka |
| [**stock**](https://github.com/yangtaeyoung93/stock) | 재고 감소 동시성 문제를 5가지 락 전략으로 해결하고 100건 동시 요청으로 검증 | 비관/낙관 락 · MySQL Named Lock · Redis(Lettuce, Redisson) |
| [**email-send-consumer**](https://github.com/yangtaeyoung93/email-send-consumer) | Kafka 이메일 발송의 실패 재시도와 DLT 처리 | Spring Kafka · @RetryableTopic · Exponential Backoff · DLT |
| [**commerce-example**](https://github.com/yangtaeyoung93/commerce-example) | 멀티 모듈(api/core/domain/infra)로 계층 의존 방향 강제 | Spring Boot 4 · QueryDSL · Redis |
| [**resume-agent-harness**](https://github.com/yangtaeyoung93/resume-agent-harness) | 작성팀·면접관팀 AI 에이전트가 경력기술서를 쓰고 검증하는 멀티 에이전트 파이프라인 | Claude Code · Multi-Agent Workflow |

---
## 🛠 Tech Stack

### Backend
![Java](https://img.shields.io/badge/Java-17%20%7C%2021-007396?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x%20%7C%204.x-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![JPA](https://img.shields.io/badge/JPA-Hibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white)
![QueryDSL](https://img.shields.io/badge/QueryDSL-0769AD?style=for-the-badge)
![MyBatis](https://img.shields.io/badge/MyBatis-red?style=for-the-badge)

### Database
![MySQL](https://img.shields.io/badge/MySQL-8.x-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

### Messaging / Infra
![Kafka](https://img.shields.io/badge/Kafka-Event--Driven-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

### AI-Assisted Development
![Claude Code](https://img.shields.io/badge/Claude%20Code-Multi--Agent-D97757?style=for-the-badge&logo=anthropic&logoColor=white)

---
## 🎯 Goal

> "안정적인 시스템을 만들 줄 아는 개발자에서
> **확장 가능한 플랫폼을 설계하는 개발자**로 성장하는 것"

지금보다 한 단계 더 복잡한 문제를 다룰 수 있는 개발자가 되는 것을 목표로 하고 있습니다.

---
## 🪧 Blog
[![Velog](https://img.shields.io/badge/Velog-Tech%20Notes-20C997?style=for-the-badge&logo=velog&logoColor=white)](https://velog.io/@yangtaeyoung93/posts)
