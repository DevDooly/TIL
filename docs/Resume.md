---
title: Backend Engineer - Career Profile
---

# Backend Engineer · 공개 경력 요약

실무에서 맡은 개발·운영 업무와 문제 해결 경험을 정리했다.

## 주요 업무

미리비트에서 Java·Spring Boot 기반 프로젝트를 지속적으로 개발하고 유지보수하고 있다. 데이터 처리 로직과 프로젝트 구조를 개선하고, Kafka 관련 버그 분석·수정 및 버전 업그레이드 업무를 수행했다.

### 폐쇄망에서의 Hadoop 이관과 Kubernetes 운영

Hadoop과 Kubernetes 관련 업무는 모두 외부 인터넷과 분리된 **폐쇄망(Air Gap)**에서 진행했다.

- **Hadoop** 2.x에서 3.x로 전환할 때 Docker에서 Apache Bigtop으로 패키지를 빌드하고 Ansible로 배포했다. HDFS 노드별 저장 공간 사용률을 확인하고 데이터가 쏠리면 재분배했다.
- Hadoop·HDFS 기반 환경을 **Kubernetes**와 MinIO로 전환하는 작업에 참여했다. Spring Boot 서비스의 Helm 차트를 작성하고 Jenkins로 빌드를 자동화했다. Argo CD가 Git의 배포 설정을 클러스터에 반영하도록 구성하고 Harbor에서 이미지 취약점을 점검했다.

## 문제 해결과 개발 방식

- 레거시 코드 분석에 LLM을 적극 활용해 반도체 수율 개선을 지원하는 수학적 로직의 계산 복잡도를 낮추고 시간 동기화 관련 오류를 수정했다.
- 프로젝트의 구현 방식과 코딩 스타일을 일관되게 정리했다.
- Virtual Thread 적용 과정의 pinning 이슈를 해결한 경험이 있다. 관련 문서에서는 JDK·라이브러리 버전과 진단 근거를 구분한다.

세부 알고리즘의 전후 복잡도와 성능·운영 지표는 이 요약에 포함하지 않았다.

## 관련 기록

- [LLM을 활용한 레거시 개선과 검증 기록](LLM_Development/Legacy_Code_Improvement.md)
- [Kafka 파티셔너 불균형 진단](Infrastructure/MessageBroker/Kafka/Producer_Partitioner_Issue.md)
- [Consumer의 종료와 처리 완료 offset](Infrastructure/MessageBroker/Kafka/Consumer_Safe_Shutdown.md)
- [Virtual Thread pinning 진단](Language/Java/Virtual_Threads_FTP_Pinning.md)
- [트러블슈팅 문서 모음](Troubleshooting/README.md)

## 학습

**CKA 준비 중**이다. Kubernetes 운영·장애 대응과 복원 실습을 학습 기록으로 정리한다. Apache Arrow, GitOps, AI 도구 등 위키의 다른 주제는 각 문서의 적용 범위를 확인한다.

- [GitHub](https://github.com/DevDooly)
- [TIL Wiki](https://devdooly.github.io/TIL/)
