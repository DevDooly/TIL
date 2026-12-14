# 📚 TIL 전체 문서 목차

모든 기술 지식을 한눈에 확인하고 바로 이동할 수 있습니다.

## 📁 Troubleshooting

* [트러블슈팅과 기술 검증 기록](Troubleshooting/README.md)
    * [FTP 처리와 Virtual Thread](Language/Java/Virtual_Threads_FTP_Pinning.md)
    * [Kubernetes의 Virtual Thread](Language/Java/Virtual_Threads_in_K8s.md)
    * [Kafka Consumer pinning](Language/Java/SpringBoot/Virtual_Thread_Pinning_Kafka.md)
    * [JDBI 실행기 격리](Language/Java/SpringBoot/JDBI_VT_Pinning_Solution.md)
    * [JDBI FetchSize](Data/Database/JDBI_FetchSize_and_VirtualThreads.md)
    * [연결된 GZIP 해제](Language/Java/Concatenated_Gzip_Decompression.md)
    * [K8s Spring 프로파일](Language/Java/SpringBoot/Spring_Profile_Priority_in_K8s.md)
    * [로깅 YAML/XML 전환](Language/Java/SpringBoot/Logging_Config_Migration_YAML_to_XML.md)
    * [SLF4J key-value와 ECS](Language/Java/SpringBoot/Logging_ECS_XML_Encoder.md)
    * [RoundRobin 불균형](Infrastructure/MessageBroker/Kafka/Producer_Partitioner_Issue.md)
    * [파티셔너 변화](Infrastructure/MessageBroker/Kafka/Partitioner_Evolution_and_Imbalance.md)
    * [abortOnNewBatch](Infrastructure/MessageBroker/Kafka/AbortOnNewBatch_Issue.md)
    * [Consumer 종료](Infrastructure/MessageBroker/Kafka/Consumer_Safe_Shutdown.md)
    * [메시지 크기 설정](Infrastructure/MessageBroker/Kafka/Kafka_Message_Size_Configuration.md)
    * [Hadoop/Tez RX 오류](Infrastructure/Hadoop/Tez_Job_Slowness_Network_RX.md)
    * [대용량 파일 전송](Infrastructure/Linux/Large_File_Transfer.md)
    * [MinIO 버전별 삭제](Infrastructure/MinIO/MinIO_Versioning_Deletion_Issue.md)
    * [etcd 백업과 복원](Infrastructure/Kubernetes/CKA/ETCD_Backup_Restore.md)
    * [fsGroup·SGID와 Java readiness 초기화](Troubleshooting/FsGroup_Setgid_Java_Readiness.md)
    * [Oracle LOB 공간](Data/Database/Oracle_LOB_Segment.md)
    * [Avro result 충돌](Data/Avro_HashCode_Field_Naming_Conflict.md)
    * [LLM을 활용한 레거시 개선](LLM_Development/Legacy_Code_Improvement.md)

## 📁 Language

* [☕ Language & Runtime Ecosystem](Language/README.md)
    * **Java**
        * [☕ Java & JVM Ecosystem](Language/Java/README.md)
        * [Apache Arrow BufferAllocator 관리 및 멀티스레드 활용 가이드](Language/Java/Apache_Arrow_BufferAllocator_Management.md)
        * [Apache Arrow를 이용한 Java-Python 고성능 데이터 공유 가이드](Language/Java/Apache_Arrow_Memory_Mapped_File.md)
        * [Caffeine Cache: 고성능 Java 로컬 캐시 가이드](Language/Java/Caffeine_Cache.md)
        * [Java/Spring Boot: 현재 스레드가 가상 스레드인지 확인하는 방법](Language/Java/Check_Virtual_Thread.md)
        * [Java: Collections.emptyList() vs List.of() 비교](Language/Java/Collections.emptyList_vs_List.of.md)
        * [Java: 연결된 GZIP 멤버 압축 해제](Language/Java/Concatenated_Gzip_Decompression.md)
        * [Java Effectively Final](Language/Java/Effectively_Final.md)
        * [Java Garbage Collection (GC)](Language/Java/Garbage_Collection.md)
        * [Google Java Style Guide](Language/Java/Google_Java_Style_Guide.md)
        * [올리브영 HackerRank Java 코딩테스트 준비](Language/Java/HackerRank_Coding_Test_Preparation.md)
        * [Java HttpClient · HttpRequest · HttpResponse 기반 JSON REST API 호출 예제](Language/Java/HttpClient_REST_API_JSON_Example.md)
        * [JDK 25 Docker Base 이미지 선택과 업그레이드 검증](Language/Java/JDK25_Docker_Base_Image_Selection.md)
        * [Java 코딩테스트 1일차부터 5일차 연습문제와 풀이](Language/Java/Java_Coding_Test_Practice.md)
        * [Kubernetes Java 데몬 리소스 산정: CPU, JVM, Virtual Thread](Language/Java/Java_Resource_Sizing_in_K8s.md)
        * [Java 버전 관리 도구 `jenv`와 `JEP`(JDK Enhancement Proposal) 정리](Language/Java/Jenv_and_JEP_Guide.md)
        * [Java Memory Structure (JVM Runtime Data Areas)](Language/Java/Memory.md)
        * [Java: Scoped Value - 가상 스레드 시대를 위한 새로운 데이터 공유 메커니즘](Language/Java/Scoped_Value.md)
        * [Java/Spring Boot와 Python 연동 가이드](Language/Java/Spring_Python_Integration.md)
        * [Java ThreadPoolExecutor와 거부 정책(Rejection Policy)](Language/Java/ThreadPoolExecutor.md)
        * [Virtual Thread: FTP 처리의 Pinning 진단](Language/Java/Virtual_Threads_FTP_Pinning.md)
        * [Kubernetes에서 Virtual Thread 운영 시 확인할 것](Language/Java/Virtual_Threads_in_K8s.md)
        * **Versions**
            * [Java Versions History](Language/Java/Versions/README.md)
            * [Java 11: The Cloud Native LTS Standard](Language/Java/Versions/Java11.md)
            * [Java 17: Modernization and Productivity](Language/Java/Versions/Java17.md)
            * [Java 21: Next-Gen Concurrency and Performance](Language/Java/Versions/Java21.md)
            * [Java 25: 정식 기능과 Preview 구분](Language/Java/Versions/Java25.md)
            * [Java 8: Modern Java의 시작](Language/Java/Versions/Java8.md)
        * **Functional**
            * [Java Functional Programming](Language/Java/Functional/README.md)
            * [Functional Interfaces (함수형 인터페이스)](Language/Java/Functional/Functional_Interfaces.md)
            * [Lambda Expressions (람다 표현식)](Language/Java/Functional/Lambda.md)
            * [Optional](Language/Java/Functional/Optional.md)
            * [Stream API](Language/Java/Functional/Stream.md)
        * **SpringBoot**
            * [🍃 Spring Boot Framework](Language/Java/SpringBoot/README.md)
            * [Aspect-Oriented Programming (AOP)](Language/Java/SpringBoot/AOP.md)
            * [빈 후처리기 (BeanPostProcessor)](Language/Java/SpringBoot/BeanPostProcessor.md)
            * [Spring Bean Lifecycle](Language/Java/SpringBoot/Bean_Lifecycle.md)
            * [Dependency Injection (DI) & Inversion of Control (IoC)](Language/Java/SpringBoot/DI_IoC.md)
            * [Spring Boot: @EnableAutoConfiguration vs @ConfigurationPropertiesScan 비교](Language/Java/SpringBoot/EnableAutoConfiguration_vs_ConfigurationPropertiesScan.md)
            * [Netty 환경에서 Blocking 코드/라이브러리를 찾는 방법](Language/Java/SpringBoot/Finding_Blocking_Operations.md)
            * [JDBI와 Virtual Thread: 진단 후 제한된 실행기로 격리하기](Language/Java/SpringBoot/JDBI_VT_Pinning_Solution.md)
            * [Logback: LoggingEventCompositeJsonEncoder와 springProperty 활용 가이드](Language/Java/SpringBoot/Logback_JSON_Composite_Encoder.md)
            * [Spring Boot: 로깅 설정 YAML에서 XML로의 전환 (SDK 충돌 해결)](Language/Java/SpringBoot/Logging_Config_Migration_YAML_to_XML.md)
            * [Logback XML: logback-ecs-encoder를 이용한 정형 로깅 (ECS)](Language/Java/SpringBoot/Logging_ECS_XML_Encoder.md)
            * [Logstash Logback Encoder 사용 가이드](Language/Java/SpringBoot/Logstash_Logback_Encoder_Guide.md)
            * [Netflix Ribbon: 클라이언트 측 부하 분산(Load Balancing) 가이드](Language/Java/SpringBoot/Netflix_Ribbon_Guide.md)
            * [Spring Boot OAuth2 Implementation](Language/Java/SpringBoot/OAuth2_Implementation.md)
            * [Spring Cloud Gateway vs Netflix Zuul: 아키텍처 비교 및 선택 가이드](Language/Java/SpringBoot/SCG_vs_Zuul_Comparison.md)
            * [Spring Boot Introduction](Language/Java/SpringBoot/SpringBoot_Intro.md)
            * [Spring Cloud Gateway (SCG): 차세대 API Gateway 가이드](Language/Java/SpringBoot/Spring_Cloud_Gateway.md)
            * [Spring Cloud LoadBalancer: 현대적인 클라이언트 측 부하 분산 가이드](Language/Java/SpringBoot/Spring_Cloud_LoadBalancer.md)
            * [Spring Cloud Zuul: API Gateway 및 동적 라우팅 가이드](Language/Java/SpringBoot/Spring_Cloud_Zuul.md)
            * [Spring Data JPA: CrudRepository 가이드](Language/Java/SpringBoot/Spring_Data_JPA_CrudRepository.md)
            * [비교: 직접 쿼리 작성(JDBI/JDBC) vs Spring Data JPA (CrudRepository)](Language/Java/SpringBoot/Spring_Data_JPA_vs_JDBI.md)
            * [K8s 환경에서의 Spring 프로파일 및 설정 우선순위 이슈](Language/Java/SpringBoot/Spring_Profile_Priority_in_K8s.md)
            * [Spring Boot 3.4: 정형 로깅(Structured Logging) 및 ECS 연동](Language/Java/SpringBoot/Structured_Logging_SpringBoot_3_4.md)
            * [ThreadPoolTaskScheduler: Spring 작업 예약 및 스레드 풀 관리](Language/Java/SpringBoot/ThreadPoolTaskScheduler.md)
            * [Spring Boot: Tomcat vs Netty 비교 가이드](Language/Java/SpringBoot/Tomcat_vs_Netty.md)
            * [Kafka Consumer와 Virtual Thread: Pinning 진단 범위](Language/Java/SpringBoot/Virtual_Thread_Pinning_Kafka.md)
            * **JPA**
                * [Spring Data JPA](Language/Java/SpringBoot/JPA/README.md)
                * [JPA Persistence Context (영속성 컨텍스트)](Language/Java/SpringBoot/JPA/Persistence_Context.md)
            * **Testing**
                * [Mockito: 단위 테스트를 위한 Mock 객체 활용 가이드](Language/Java/SpringBoot/Testing/Mockito_Guide.md)
            * **Web**
                * [Spring Web Development](Language/Java/SpringBoot/Web/README.md)
                * [Filter vs Interceptor](Language/Java/SpringBoot/Web/Filter_vs_Interceptor.md)
                * [Project Reactor (Spring WebFlux): Mono의 `publishOn` vs `subscribeOn`](Language/Java/SpringBoot/Web/Reactor_PublishOn_vs_SubscribeOn.md)
                * [Servlet vs Servlet Container](Language/Java/SpringBoot/Web/Servlet_vs_ServletContainer.md)
                * [Spring MVC (Model-View-Controller)](Language/Java/SpringBoot/Web/SpringMVC.md)
                * [Spring WebFlux (Reactive Stack)](Language/Java/SpringBoot/Web/SpringWebFlux.md)
    * **NodeJs**
        * [Node.js](Language/NodeJs/README.md)
        * [Yarn Berry (Yarn v2+)](Language/NodeJs/Yarn Berry.md)
        * [⚡ Libuv & Node.js 비동기 I/O 아키텍처](Language/NodeJs/libuv.md)
    * **Python**
        * [🐍 Python Engineering & Concurrency](Language/Python/README.md)
        * [client.py](Language/Python/AIOHTTP vs Flask.md)
        * [Stream](Language/Python/Asyncio_Streams.md)
        * [Comprehension](Language/Python/Comprehension.md)
        * [🐍 Python Decorator (데코레이터)](Language/Python/Decorator.md)
        * [Designing Modules in Python (모듈 설계)](Language/Python/Designing Modules in Python.md)
        * [FastAPI의 동시성(Concurrency) 처리 메커니즘](Language/Python/FastAPI_Concurrency_Mechanism.md)
        * [Gunicorn vs Uvicorn: 개념과 운영 환경 구축 전략](Language/Python/Gunicorn_vs_Uvicorn.md)
        * [폐쇄망 환경 Python 3.12 설치 가이드 (최신 안정 버전)](Language/Python/Offline_Installation_Guide.md)
        * [오프라인 환경에서 `venv` 및 `pip` 패키지 설치 가이드](Language/Python/Offline_Venv_Pip_Guide.md)
        * [Imports](Language/Python/Refactoring.md)
        * [SQLAlchemy](Language/Python/SQLAlchemy.md)
        * [Python Web Server 실행 방식 비교: `python main.py` vs CLI Runner](Language/Python/Server_Execution_Methods.md)
        * [Socket Programming](Language/Python/Socket Programming.md)
        * [socketserver](Language/Python/SocketServer.md)
        * [orjson](Language/Python/orjson.md)
        * [Retry](Language/Python/retry.md)
        * [Tokenizer](Language/Python/tokenizer.md)
        * [venv vs Conda: 어떤 가상환경을 선택해야 할까?](Language/Python/venv_vs_Conda.md)
        * [MetaClass (메타클래스)](Language/Python/메타클래스.md)
        * [정적메소드 (@staticmethod, @classmethod)](Language/Python/정적메소드.md)
        * **pika**
            * [Pika (Python RabbitMQ / AMQP 0-9-1 클라이언트)](Language/Python/pika/README.md)

## 📁 Infrastructure

* [🏗️ Infrastructure & Cloud Native](Infrastructure/README.md)
* [모의 카나리 (Synthetic Canary Monitoring)](Infrastructure/Synthetic_Canary_Monitoring.md)
    * **MessageBroker**
        * [Message Broker (메시지 브로커)](Infrastructure/MessageBroker/README.md)
        * [AMQP (Advanced Message Queuing Protocol)](Infrastructure/MessageBroker/AMQP.md)
        * [NATS (Neural Autonomic Transport System)](Infrastructure/MessageBroker/NATS.md)
        * [RabbitMQ vs Kafka](Infrastructure/MessageBroker/RabbitMQ 그리고 Kafka.md)
        * **Kafka**
            * [Apache Kafka](Infrastructure/MessageBroker/Kafka/README.md)
            * [Kafka: abortOnNewBatch와 파티셔너 중복 호출](Infrastructure/MessageBroker/Kafka/AbortOnNewBatch_Issue.md)
            * [Kafka Consumer: 특정 Offset 재소비 (Seek API)](Infrastructure/MessageBroker/Kafka/Consumer_Offset_Control.md)
            * [Kafka Consumer: wakeup과 close, 처리 완료 offset](Infrastructure/MessageBroker/Kafka/Consumer_Safe_Shutdown.md)
            * [Kafka DLQ(Dead Letter Queue) 개념, 메시지 확인 및 구현 가이드](Infrastructure/MessageBroker/Kafka/Kafka_DLQ_Guide.md)
            * [Kafka 메시지 크기 제한: Producer·Topic·Consumer 구분](Infrastructure/MessageBroker/Kafka/Kafka_Message_Size_Configuration.md)
            * [Kafka Broker 롤링 재시작 가이드 (3대 HA 구성)](Infrastructure/MessageBroker/Kafka/Kafka_Rolling_Restart_Guide.md)
            * [Kafka 파티션 전략: 개수 산정과 증가 시 고려사항](Infrastructure/MessageBroker/Kafka/Partition_Strategy.md)
            * [Kafka Producer: 파티셔닝 변화와 불균형 진단](Infrastructure/MessageBroker/Kafka/Partitioner_Evolution_and_Imbalance.md)
            * [Kafka Producer: RoundRobinPartitioner 불균형과 수정 버전](Infrastructure/MessageBroker/Kafka/Producer_Partitioner_Issue.md)
            * [Kafka Producer: 파티셔너 정책과 설정](Infrastructure/MessageBroker/Kafka/Producer_Partitioner_Policy.md)
            * [Spring Kafka: 테스트 코드에서 단일 메시지 소비](Infrastructure/MessageBroker/Kafka/Spring_Kafka_Test.md)
    * **Jenkins**
        * [Jenkins (젠킨스)](Infrastructure/Jenkins/README.md)
        * [Jenkins 실전 사용 예시 (Pipeline)](Infrastructure/Jenkins/Examples.md)
        * [Jenkins 설치 가이드](Infrastructure/Jenkins/Installation_Docker_Linux.md)
        * [Jenkins 설치 가이드 (Kubernetes)](Infrastructure/Jenkins/Installation_K8s.md)
        * [Jenkins 사용 방법 및 실무 설정 가이드](Infrastructure/Jenkins/Usage.md)
    * **Docker**
        * [Docker](Infrastructure/Docker/README.md)
        * [Docker 이미지 버전 관리(Versioning) 전략](Infrastructure/Docker/docker_image_versioning_strategy.md)
        * [Dockerfile](Infrastructure/Docker/dockerfile.md)
        * [Docker: No space left on device 해결 방법](Infrastructure/Docker/no space left on device.md)
    * **Kubernetes**
        * [☸️ Kubernetes](Infrastructure/Kubernetes/README.md)
        * [Apache YuniKorn: Kubernetes 배치·빅데이터·AI 리소스 스케줄러](Infrastructure/Kubernetes/Apache_YuniKorn.md)
        * [🎡 Kubernetes Operator 패턴](Infrastructure/Kubernetes/Operator_Pattern.md)
        * **CKA**
            * [Kubernetes CKA 학습 목차](Infrastructure/Kubernetes/CKA/README.md)
            * [0. CKA 시험 개요 및 팁](Infrastructure/Kubernetes/CKA/CKA_Exam_Tips.md)
            * [1. 클러스터 아키텍처 및 컴포넌트](Infrastructure/Kubernetes/CKA/Cluster_Architecture.md)
            * [2.4 설정 관리 (ConfigMaps & Secrets)](Infrastructure/Kubernetes/CKA/ConfigMaps_Secrets.md)
            * [부록: etcd 백업과 복원 (운영 참고)](Infrastructure/Kubernetes/CKA/ETCD_Backup_Restore.md)
            * [3.2 인그레스 라우팅 (Ingress)](Infrastructure/Kubernetes/CKA/Ingress.md)
            * [부록: JSONPath 및 명령형 커맨드 치트시트](Infrastructure/Kubernetes/CKA/JSONPath_Cheatsheet.md)
            * [부록: Killer.sh 모의고사 활용과 시험 체크리스트](Infrastructure/Kubernetes/CKA/Killer_sh_Strategy.md)
            * [1.1 Kubeadm 클러스터 설치 및 업그레이드](Infrastructure/Kubernetes/CKA/Kubeadm_Install_Upgrade.md)
            * [2.5 멀티 컨테이너 파드 & 네이티브 사이드카 (Multi-Container Pods)](Infrastructure/Kubernetes/CKA/Multi_Container_Pods.md)
            * [3.3 네트워크 정책 (NetworkPolicy)](Infrastructure/Kubernetes/CKA/Network_Policy.md)
            * [1.2 RBAC (Role-Based Access Control)](Infrastructure/Kubernetes/CKA/RBAC_Authorization.md)
            * [2.3 리소스 제한 (Requests & Limits)](Infrastructure/Kubernetes/CKA/Resource_Limits.md)
            * [2.2 스케줄링 제어 (Scheduling)](Infrastructure/Kubernetes/CKA/Scheduling.md)
            * [3.1 서비스 네트워킹 (Services)](Infrastructure/Kubernetes/CKA/Services.md)
            * [4.1 PV & PVC 스토리지 (Persistent Volumes & Claims)](Infrastructure/Kubernetes/CKA/Storage_PV_PVC.md)
            * [4.2 StorageClass와 동적 프로비저닝](Infrastructure/Kubernetes/CKA/Storage_StorageClass.md)
            * [CKA 2주 학습 계획](Infrastructure/Kubernetes/CKA/Study_Plan_2Weeks.md)
            * [5.2 컨트롤 플레인 트러블슈팅](Infrastructure/Kubernetes/CKA/Troubleshooting_Cluster.md)
            * [5.3 노드 및 네트워크 트러블슈팅](Infrastructure/Kubernetes/CKA/Troubleshooting_Nodes_Network.md)
            * [5.1 파드 트러블슈팅](Infrastructure/Kubernetes/CKA/Troubleshooting_Pods.md)
            * [2.1 워크로드 (Pod, Deployment, DaemonSet 등)](Infrastructure/Kubernetes/CKA/Workloads.md)
    * **Hadoop**
        * [Hadoop (Apache Hadoop)](Infrastructure/Hadoop/README.md)
        * [Hadoop NameNode High Availability (HA)](Infrastructure/Hadoop/NameNode_HA.md)
        * [Hadoop/Tez: 특정 노드 네트워크 RX Error로 인한 작업 지연 이슈](Infrastructure/Hadoop/Tez_Job_Slowness_Network_RX.md)
    * **OracleCloud**
        * [Oracle Cloud Free Tier (오라클 클라우드 프리티어)](Infrastructure/OracleCloud/README.md)
        * [HAProxy를 통한 Oracle DB 접속 지연 진단 가이드](Infrastructure/OracleCloud/HAProxy_Oracle_Latency_Diagnosis.md)
    * **Hazelcast**
        * [🌰 Hazelcast (IMDG)](Infrastructure/Hazelcast/README.md)
        * [인메모리 데이터베이스(IMDB) vs 인메모리 데이터 그리드(IMDG)](Infrastructure/Hazelcast/IMDB_vs_IMDG.md)
    * **MinIO**
        * [MinIO](Infrastructure/MinIO/README.md)
        * [MinIO Java Client 사용 예제](Infrastructure/MinIO/Java_Client_Examples.md)
        * [MinIO 수명 주기 관리 (Lifecycle / ILM)](Infrastructure/MinIO/Lifecycle.md)
        * [MinIO Client (mc) 설치 및 사용 가이드](Infrastructure/MinIO/MinIO_Client_mc.md)
        * [MinIO: 버저닝(Versioning) 활성화 후 파일이 영구 삭제되지 않는 이슈](Infrastructure/MinIO/MinIO_Versioning_Deletion_Issue.md)
        * [MinIO와 Goroutine: 고성능 오브젝트 스토리지의 동시성 아키텍처](Infrastructure/MinIO/MinIO_and_Goroutine.md)
        * [MinIO 버저닝 (Versioning)](Infrastructure/MinIO/Versioning.md)
    * **ArgoCD**
        * [ArgoCD](Infrastructure/ArgoCD/README.md)
        * [ArgoCD 실전 사용 예시 (App of Apps, Kustomize, ApplicationSet)](Infrastructure/ArgoCD/Examples.md)
        * [ArgoCD 설치 가이드](Infrastructure/ArgoCD/Installation.md)
        * [ArgoCD 사용 방법 및 운영 가이드](Infrastructure/ArgoCD/Usage.md)
    * **Linux**
        * [🐧 Linux Administration & Performance](Infrastructure/Linux/README.md)
        * [Fail2Ban](Infrastructure/Linux/Fail2Ban.md)
        * [Ubuntu Server 초기 셋팅 가이드](Infrastructure/Linux/Initial_Setup.md)
        * [대량 파일 전송 가이드 (rsync 활용)](Infrastructure/Linux/Large_File_Transfer.md)
        * [Logrotate (로그로테이트)](Infrastructure/Linux/Logrotate.md)
        * [POSIX (Portable Operating System Interface)](Infrastructure/Linux/POSIX.md)
        * [Stdin, Stdout, Stderr (표준 스트림)](Infrastructure/Linux/Stdin, stdout, stderr.md)
        * [TL;DR (Too Long; Didn't Read)](Infrastructure/Linux/TL;DR.md)
        * [Crontab (크론탭)](Infrastructure/Linux/crontab.md)

## 📁 Data

* [💾 Data Systems & Storage Architecture](Data/README.md)
* [Apache Avro: result 필드와 hashCode 지역 변수 충돌](Data/Avro_HashCode_Field_Naming_Conflict.md)
* [[Chapter 1] Avro 스키마 설계 및 Spark·Trino 로컬 레이크하우스 공통 인프라 구성](Data/Avro_Iceberg_Trino_Ch1_Schema_and_Infra.md)
* [[Chapter 2] Java에서 Apache Avro로 `.avro` 컨테이너 파일 생성 및 검증](Data/Avro_Iceberg_Trino_Ch2_Java_Avro_Writer.md)
* [[Chapter 3] Apache Spark로 Avro 파일을 읽어 Iceberg(Parquet) 테이블로 변환·적재](Data/Avro_Iceberg_Trino_Ch3_Spark_Avro_to_Iceberg.md)
* [[Chapter 4] Trino에서 Iceberg 카탈로그 연결 및 Parquet 데이터·메타데이터 교차 검증](Data/Avro_Iceberg_Trino_Ch4_Trino_Query_and_Metadata.md)
* [[Chapter 5] 운영 고도화 — 스키마 진화(Schema Evolution), 소파일 Compaction, 스냅샷 만료](Data/Avro_Iceberg_Trino_Ch5_Schema_Evolution_and_Maintenance.md)
* [Java Avro 저장부터 Spark Iceberg(Parquet) 변환·Trino 조회까지의 파이프라인 설계 및 챕터별 진행 계획](Data/Avro_Spark_Iceberg_Trino_Pipeline_Plan.md)
* [ELK Stack](Data/ELK.md)
* [Iceberg snapshot 만료와 공유 data 파일 보존을 따로 검증하기](Data/Iceberg_Snapshot_Expiration_Lab.md)
* [로그 수집기 비교: Logstash vs Fluentd vs Fluent-bit](Data/Log_Collectors_Comparison.md)
    * **Database**
        * [Database (데이터베이스)](Data/Database/README.md)
        * [JDBI FetchSize: 드라이버 힌트와 결과 보관량 구분](Data/Database/JDBI_FetchSize_and_VirtualThreads.md)
        * [비관적 락(Pessimistic Lock) vs 낙관적 락(Optimistic Lock) & 실무 동시성 제어 전략](Data/Database/Locking_Strategy.md)
        * [MongoDB](Data/Database/MongoDB.md)
        * [Oracle JSON 컬럼 저장 및 활용 가이드](Data/Database/Oracle_JSON_Column_Guide.md)
        * [Oracle LOB Segment 및 ORA-01692 에러 조치](Data/Database/Oracle_LOB_Segment.md)
        * [⚡ Redis (Remote Dictionary Server)](Data/Database/Redis.md)
        * [SQL Naming Convention (SQL 명명 규칙)](Data/Database/SQL_Naming_Convention.md)

## 📁 AI

* [AI Tools & Agents](AI/README.md)
* [Antigravity CLI (agy) vs OpenCode (with Gemini) 비교 가이드](AI/AGY_vs_OpenCode_Comparison.md)
* [AI Agent 개발 직군의 의미와 실전 엔지니어링 가이드](AI/AI_Agent_Developer_Role_and_Engineering.md)
* [AI 코딩 에이전트 오케스트레이터: Orca vs Paseo](AI/AI_Coding_Agent_Orchestrators_Orca_Paseo.md)
* [Antigravity CLI - 자동 승인(Auto-Approve) 및 권한 설정 가이드](AI/Antigravity_CLI_Configuration.md)
* [Antigravity CLI (`agy`) 스킬 설치, 설정 및 활용 가이드](AI/Antigravity_CLI_Skills_Guide.md)
* [Claude CLI - 다중 모델(Multi-Model) 및 DeepSeek 연동 가이드 (Windows)](AI/Claude_CLI_DeepSeek_Setup.md)
* [Gemini 4 Argon 추론 단계(Low · Medium · High) 성능 및 비용 비교](AI/Gemini_4_Argon_Reasoning_Levels.md)
* [Gemini CLI](AI/Gemini_CLI.md)
* [IntelliJ IDEA Marketplace 무료 플러그인과 AI CLI(사내 DeepSeek · Antigravity) 연동 가이드](AI/IntelliJ_ACP_and_Internal_LLM_Integration_Guide.md)
* [사내 Local LLM 다중 API 키 로드밸런싱 및 에이전트 병렬 실행 가이드](AI/Local_LLM_Multi_Key_Parallel_Execution_Guide.md)
* [상황별 MCP 선택과 빠른 연결](AI/MCP_Selection_Guide.md)
* [MCP (Model Context Protocol) 서버 개발 및 연동 가이드](AI/MCP_Server_Development_Guide.md)
* [Windows에서 Obsidian과 Claude Code(DeepSeek API) 연동 및 AI 문서 정리 가이드](AI/Obsidian_Claude_Code_DeepSeek_Guide.md)
* [Ollama](AI/Ollama.md)
* [OpenClaw](AI/OpenClaw.md)
* [OpenCode](AI/OpenCode.md)
* [Paseo 설치 및 모바일 원격 제어 설정 가이드](AI/Paseo_Setup_and_Usage.md)
* [Qwen CLI - API Key 재등록 및 설정 가이드](AI/Qwen_CLI_Setup.md)
* [TurboQuant: 초거대 언어 모델(LLM) 최적화의 혁신](AI/TurboQuant.md)
* [TypeSafe AI Jev (`jev.`): 비생성형 인공지능 의사결정 모델(System One Model)](AI/TypeSafe_AI_Jev.md)
* [n8n (Nodemation)](AI/n8n.md)

## 📁 LLM_Development

* [LLM Development Guide (LLM 개발 가이드)](LLM_Development/README.md)
* [AI 명령 설계(Prompting · Context · Harness) 방법론 및 주기적 운영 가이드](LLM_Development/AI_Command_and_Prompting_Methodology.md)
* [Backend Development with LLM (백엔드 개발 시 LLM 활용 가이드)](LLM_Development/Backend_Development_Checklist.md)
* [LLM을 활용한 레거시 코드 개선과 검증 기록](LLM_Development/Legacy_Code_Improvement.md)
* [AI가 제안한 UTC 구간 계산을 테스트와 JMH로 확인하기](LLM_Development/UTC_Window_Analysis_Case.md)
* [Web Development with LLM (웹 개발 시 LLM 활용 가이드)](LLM_Development/Web_Development_Checklist.md)

## 📁 ComputerScience

* [🏛️ Computer Science & Fundamental Systems](ComputerScience/README.md)
    * **Security**
        * [Security (보안)](ComputerScience/Security/README.md)
        * [JWT (JSON Web Token) 및 인증 방식 비교](ComputerScience/Security/JWT.md)
        * [OAuth 2.0 (Open Authorization 2.0)](ComputerScience/Security/OAuth2.md)
        * [OIDC (OpenID Connect)](ComputerScience/Security/OIDC.md)
    * **DesignPattern**
        * [Design Pattern (디자인 패턴)](ComputerScience/DesignPattern/README.md)
        * [State Pattern (상태 패턴)](ComputerScience/DesignPattern/StatePattern.md)
    * **SoftwareEngineering**
        * [Behavior-Driven Development (BDD)](ComputerScience/SoftwareEngineering/BDD.md)
        * [소프트웨어 버저닝 (Software Versioning)](ComputerScience/SoftwareEngineering/Versioning.md)
    * **FileSystem**
        * [File System (파일 시스템)](ComputerScience/FileSystem/FileSystem.md)
        * [HDF5 (Hierarchical Data Format version 5)](ComputerScience/FileSystem/HDF5.md)
        * [LMDB (Lightning Memory-Mapped Database)](ComputerScience/FileSystem/LMDB (Sysmas Lightning Memory-mapped Database).md)
        * [대량의 이미지를 파일시스템에 저장할 때](ComputerScience/FileSystem/대량의 이미지를 파일시스템에 저장할 때.md)
    * **Architecture**
        * [Architecture (시스템 아키텍처)](ComputerScience/Architecture/README.md)
        * [엣지 컴퓨팅 (Edge Computing)](ComputerScience/Architecture/Edge_Computing.md)
        * [고가용성 (High Availability, HA)](ComputerScience/Architecture/High_Availability.md)
        * [파이프라인 (Pipeline)](ComputerScience/Architecture/Pipeline.md)
    * **Network**
        * [Network (네트워크)](ComputerScience/Network/README.md)
        * [OSI 7 Layer (OSI 7 계층)](ComputerScience/Network/OSI 7 Layer.md)
        * [RPC (Remote Procedure Call)](ComputerScience/Network/RPC.md)
        * [Socket (소켓)](ComputerScience/Network/Socket.md)
        * [Subnetwork (서브넷)](ComputerScience/Network/Subnetwork.md)
        * **DNS**
            * [DNS와 NameServer: 개념 이해 및 리눅스 설정 가이드](ComputerScience/Network/DNS/DNS_and_NameServer.md)
    * **OperatingSystem**
        * [Endianness (엔디언)](ComputerScience/OperatingSystem/Endianness.md)

## 📁 Web

* [🌐 Web Technologies & Architecture](Web/README.md)
    * **Framework**
        * [Vuejs.md](Web/Framework/Vuejs.md)
    * **Concepts**
        * [Ajax 그리고 CSR, SSR.md](Web/Concepts/Ajax 그리고 CSR, SSR.md)
        * [OpenAPI vs Swagger: 개념 차이와 선택 가이드](Web/Concepts/OpenAPI_vs_Swagger.md)
        * [Scalar: 현대적이고 아름다운 API 문서화 도구 가이드](Web/Concepts/Scalar_UI.md)
        * [🌐 WebRTC (Web Real-Time Communication)](Web/Concepts/WebRTC.md)

## 📁 Tools

* [⚙️ Engineering & Build Tools](Tools/README.md)
    * **Build**
        * [Java 코드 포맷터 비교: google-java-format vs palantir-java-format](Tools/Build/Java_Code_Formatters_Comparison.md)
        * [Apache Maven: 자바 빌드 자동화 도구 가이드](Tools/Build/Maven.md)
        * [Maven Classifier와 Hive-JDBC Standalone 활용 가이드](Tools/Build/Maven_Classifier_and_Hive_JDBC.md)
        * [Maven Shade Plugin: Uber-JAR 생성 및 패키지 재배치](Tools/Build/Maven_Shade_Plugin.md)
        * [Spotless: 코드 스타일 자동화 도구](Tools/Build/Spotless.md)
    * **Github**
        * [GitHub Actions MkDocs 배포 실패 (Plugin Missing)](Tools/Github/Action_Deploy_Fail.md)
        * [GitHub 프로필 메인 페이지(Profile README) 꾸미기 가이드](Tools/Github/Profile_README_Guide.md)
    * **Git**
        * [Monorepo vs Polyrepo](Tools/Git/Monorepo_vs_Polyrepo.md)
        * [Git Remote Settings (원격 저장소 관리)](Tools/Git/Remote_Settings.md)
        * [Git Submodules (서브모듈)](Tools/Git/Submodules.md)
        * [Git Tag](Tools/Git/Tag.md)
        * [Git Tips](Tools/Git/Tips.md)
    * **OpenSource**
        * [FFmpeg](Tools/OpenSource/FFmpeg.md)
    * **Terminal**
        * [Terminal Tools](Tools/Terminal/README.md)
        * [Tmux (Terminal Multiplexer)](Tools/Terminal/Tmux.md)

## 📁 Templates

* [📋 문서 양식 (Templates)](Templates/README.md)
* [[양식] 기술 이슈 분석 및 리포트](Templates/Issue_Report_Template.md)
* [[양식] 신규 개발 정의 문서](Templates/New_Development_Definition_Template.md)

