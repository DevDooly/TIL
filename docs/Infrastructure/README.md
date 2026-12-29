---
title: Cloud, DevOps & Infrastructure Architecture
---

# 🏗️ Infrastructure & Cloud Native

[Hadoop](Hadoop/README.md) 클러스터 이관과 [Kubernetes](Kubernetes/README.md) 전환·운영은 모두 외부 인터넷과 분리된 **폐쇄망(Air Gap)**에서 진행했습니다. [공개 경력 요약](../Resume.md)에 직접 맡은 업무를 정리했습니다.

이 문서 모음에는 실무 기록 외에도 CKA 학습 자료, 공개 예제, 개인 실험이 포함되어 있습니다.

---

## 📚 주요 기술 분야 및 문서

### 1. Distributed Streaming & Messaging

* **[Apache Kafka 심층 아키텍처](MessageBroker/Kafka/README.md)**:
  * **[Partitioner Evolution & Imbalance](MessageBroker/Kafka/Partitioner_Evolution_and_Imbalance.md)**: 최신 Kafka Partitioner 동작 원리 및 파티션 불균형 해결
  * **[Producer Partitioner Policy & Issue](MessageBroker/Kafka/Producer_Partitioner_Issue.md)**: RoundRobin 중복 호출과 KAFKA-17632 수정 버전
  * **[Consumer Safe Shutdown](MessageBroker/Kafka/Consumer_Safe_Shutdown.md)**: 컨슈머 Graceful Shutdown 및 `IllegalStateException` 방지
  * **[Consumer Offset Control](MessageBroker/Kafka/Consumer_Offset_Control.md)**: 수동 커밋 및 정확한 1회 처리(Exactly-Once) 전략
  * **[Kafka Message Size Configuration](MessageBroker/Kafka/Kafka_Message_Size_Configuration.md)**: 대용량 메시지 전송을 위한 브로커/프로듀서/컨슈머 설정
* **[NATS](MessageBroker/NATS.md)**: 초경량 고성능 클라우드 네이티브 메시징 시스템
* **[AMQP Protocol](MessageBroker/AMQP.md)**: Advanced Message Queuing Protocol 구조 및 RabbitMQ 아키텍처

### 2. Container & Kubernetes Orchestration

* **[Kubernetes 핵심 개념](Kubernetes/README.md)**:
  * **[CKA (Certified Kubernetes Administrator) 핵심 가이드](Kubernetes/CKA/README.md)**: 클러스터 아키텍처, RBAC 권한 관리, 네트워크 정책
  * **[Operator Pattern](Kubernetes/Operator_Pattern.md)**: CRD와 컨트롤러를 이용한 K8s 자동화 패턴
  * **[Apache YuniKorn](Kubernetes/Apache_YuniKorn.md)**: 계층적 리소스 큐·Gang Scheduling 기반 K8s 배치/AI 스케줄러 및 Volcano·Kueue 비교
* **[Docker 컨테이너화 가이드](Docker/README.md)**:
  * **[Docker Image Versioning Strategy](Docker/docker_image_versioning_strategy.md)**: 멀티 환경 배포를 위한 태깅 및 불변성 전략
  * **[Dockerfile 작성 가이드](Docker/dockerfile.md)**: 멀티 스테이지 빌드 및 이미지 크기 최적화

### 3. Continuous Integration & GitOps (CI/CD)

* **[ArgoCD GitOps 배포 자동화](ArgoCD/README.md)**: 선언적 GitOps 배포 아키텍처, K8s 매니페스트 동기화 및 롤백
  * **[ArgoCD 실전 예제](ArgoCD/Examples.md)**: 멀티 클러스터 배포 및 헬스 체크
* **[Jenkins 파이프라인 가이드](Jenkins/README.md)**:
  * **[Kubernetes 기반 Jenkins 설치](Jenkins/Installation_K8s.md)**: Dynamic Pod Agent 기반의 탄력적 빌드 환경 구축
  * **[Jenkinsfile 파이프라인 실전 예제](Jenkins/Examples.md)**: 선언적 파이프라인 작성법

### 4. Storage & Distributed Computing

* **[MinIO (S3-Compatible Object Storage)](MinIO/README.md)**:
  * **[MinIO Lifecycle Management](MinIO/Lifecycle.md)**: 데이터 보존 정책 및 자동 삭제 룰
  * **[MinIO Client (`mc`) CLI 활용](MinIO/MinIO_Client_mc.md)**: 미러링, 백업 및 버킷 정책 관리
  * **[MinIO Java Client 연동](MinIO/Java_Client_Examples.md)**: 멀티파트 업로드 및 사전 서명 URL(Presigned URL)
* **[Hadoop Ecosystem](Hadoop/README.md)**:
  * **[NameNode High Availability (HA)](Hadoop/NameNode_HA.md)**: QJM(Quorum Journal Manager) 기반 이중화
  * **[Tez Job Slowness (Network RX Issue)](Hadoop/Tez_Job_Slowness_Network_RX.md)**: 네트워크 패킷 손실로 인한 성능 저하 디버깅
* **[Hazelcast IMDG](Hazelcast/README.md)**: 인메모리 데이터 그리드 아키텍처 (IMDB vs IMDG)
* **[모의 카나리 모니터링 (Synthetic Canary)](Synthetic_Canary_Monitoring.md)**: 가상 사용자 시나리오 기반 사전 장애 감지, AWS CloudWatch Synthetics 모의 실행(Dry Run) 및 카나리 배포·트래픽 미러링 비교
* **[Edge Computing (엣지 컴퓨팅 아키텍처)](../ComputerScience/Architecture/Edge_Computing.md)**: 클라우드·포그·엣지 계층 구조, 경량 Kubernetes(K3s/KubeEdge), CDN Edge, Store-and-Forward 연동 설계

### 5. Linux Kernel & System Administration

* **[Linux 운영 & 트러블슈팅](Linux/README.md)**:
  * **[대용량 파일 전송 가이드 (Large File Transfer)](Linux/Large_File_Transfer.md)**: `rsync`, `tar`, `netcat`을 이용한 고속 네트워크 전송 및 무결성 검증
  * **[Linux 초기 서버 세팅 & 보안](Linux/Initial_Setup.md)**: 방화벽, SSH 강화, 타임존 동기화
  * **[Fail2Ban](Linux/Fail2Ban.md)**: 무차별 대입 공격(Brute-force) 자동 차단
  * **[Logrotate](Linux/Logrotate.md)**: 대규모 로그 파일 로테이션 및 압축 관리
