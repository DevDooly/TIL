# ☸️ Kubernetes

[실무](../../Resume.md)에서 Kubernetes 전환과 서비스 배포·운영은 모두 폐쇄망(Air Gap)에서 진행했습니다. Spring Boot 서비스의 Helm 차트를 작성하고 Jenkins와 Argo CD로 빌드와 배포를 자동화했습니다. 아래 CKA 자료는 별도로 공부한 내용입니다.

Kubernetes(K8s)는 컨테이너화된 애플리케이션의 배포, 확장 및 관리를 자동화하는 오픈소스 시스템입니다. 이 섹션에서는 쿠버네티스의 일반적인 아키텍처와 핵심 개념, 그리고 CKA 자격증 준비를 위한 상세 가이드를 제공합니다.

---

## 📂 카테고리

### 1. 일반 개념 및 아키텍처 (General Concepts)

쿠버네티스를 깊이 있게 이해하기 위한 핵심 설계 패턴과 기술들을 정리합니다.

* **[Operator 패턴](Operator_Pattern.md)**: 복잡한 애플리케이션 관리를 자동화하는 설계 패턴
* **[Apache YuniKorn (배치·빅데이터·AI 스케줄러)](Apache_YuniKorn.md)**: 계층적 리소스 큐, Gang Scheduling, Admission Controller 활용 및 `kube-scheduler`·Volcano·Kueue 비교
* **[Java 데몬 리소스 산정](../../Language/Java/Java_Resource_Sizing_in_K8s.md)**: CPU request/limit과 JVM CPU 인식, 가상 스레드·메모리·HPA 운영 기준
* **[fsGroup·SGID와 Java readiness 초기화](../../Troubleshooting/FsGroup_Setgid_Java_Readiness.md)**: emptyDir 부모의 SGID 상속과 엄격한 0700 검사 충돌, Linux 재현과 수정 범위

### 2. CKA 자격증 준비 (CKA Study Guide)

Certified Kubernetes Administrator 시험 출제 범위에 맞춘 실전 지침과 기술들을 정리합니다.

* **[CKA 준비 메인](CKA/README.md)**: 시험 개요 및 도메인별 상세 목차
* **[CKA 2주 학습 계획](CKA/Study_Plan_2Weeks.md)**: 14일 학습 체크리스트 및 실전 전략
