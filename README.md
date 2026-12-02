# Sanghun Lee

Backend Engineer interested in event-driven architecture, backend reliability, and AI/RAG systems.  
I like building systems whose behavior can be explained with tests, fault injection, and observable evidence.

[![GitHub](https://img.shields.io/badge/GitHub-lsh1215-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/lsh1215)
[![Blog](https://img.shields.io/badge/Blog-sanghun--blog-000000?style=flat-square&logo=vercel&logoColor=white)](https://sanghun-blog.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-sanghunlee1215-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sanghunlee1215/)
[![Email](https://img.shields.io/badge/Email-sanghun.be%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:sanghun.be@gmail.com)

---

### Tech Stack

Language :  
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

Back-End :  
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![JPA](https://img.shields.io/badge/JPA-59666C?style=flat-square)
![QueryDSL](https://img.shields.io/badge/QueryDSL-4479A1?style=flat-square)

Database :  
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-F80000?style=flat-square&logo=oracle&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![OpenSearch](https://img.shields.io/badge/OpenSearch-005EB8?style=flat-square&logo=opensearch&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white)

Messaging :  
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white)

Deployment / Observability :  
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![k6](https://img.shields.io/badge/k6-7D64FF?style=flat-square&logo=k6&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=flat-square&logo=opentelemetry&logoColor=white)

AI / Automation :  
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-4B5563?style=flat-square)
![AI Agents](https://img.shields.io/badge/AI_Agents-111827?style=flat-square)

---

### Experience

- All4Land Software Engineer Intern (2025.09 - 2025.12)
  - Synced cultural heritage records in PostGIS and used its spatial index to load sites within the map view.
  - Built a versioned GeoJSON API for external GIS clients and reduced a nationwide response from 719 KB to 72 KB with gzip.

---

### Projects

- [FleetSentinel (with Qualcomm)](https://github.com/Qualcomm-Capstone/FleetSentinel) (2026.08 - Present)  
  Monitors autonomous vehicles in real time using MQTT and Kafka for telemetry, Flink for anomaly detection, and WebRTC for live video.

- [E-Commerce Platform](https://github.com/lsh1215/ecommerce-microservices) (2026.02 - 2026.08)  
  Spring Boot services for orders, payments, and inventory. A transactional outbox publishes order events to Kafka, and the payment service ignores duplicates.

---

### Open Source Contribution

<!--
Status labels for future updates:
- 🔵 `In Progress`    Preparing or actively revising the PR.
- 🟡 `In Review`      Open and under maintainer review.
- 🟣 `Merge Pending`  Review is mostly done; waiting for maintainer merge.
- ✅ `Merged`         Merged directly or incorporated by maintainer commit.
- ⚪ `Closed`         Closed without merge.
-->

#### Merged

- ✅ [Spring Integration #11247](https://github.com/spring-projects/spring-integration/pull/11247) : Fixed an infinite loop in MySQL metadata writes.
- ✅ [Spring Session #3870](https://github.com/spring-projects/spring-session/pull/3870) : Restored Redis session expiration events.
- ✅ [Spring Data Relational #2324](https://github.com/spring-projects/spring-data-relational/pull/2324) : Mapped unordered JDBC collections without a key column.
- ✅ [OpenSearch Java #2033](https://github.com/opensearch-project/opensearch-java/pull/2033) : Switched integration tests to Testcontainers.
- ✅ [Redis Lettuce #3809](https://github.com/redis/lettuce/pull/3809) : Fixed a skipped JFR recorder test.
- ✅ [Apache Lucene #16300](https://github.com/apache/lucene/pull/16300) : Reduced heap usage in a query test.
- ✅ [OpenSearch Java #2017](https://github.com/opensearch-project/opensearch-java/pull/2017) : Added a document lifecycle guide and sample.
- ✅ [Spring AI #4220](https://github.com/spring-projects/spring-ai/pull/4220) : Supported auto-generated document IDs in OpenSearch Serverless.

#### In Review

- 🟡 [Tesla Fleet Telemetry #594](https://github.com/teslamotors/fleet-telemetry/pull/594) : Added telemetry dispatchers for Amazon SQS and SNS.
- 🟡 [Hibernate ORM #13104](https://github.com/hibernate/hibernate-orm/pull/13104) : Fixed cursor positioning before the first row.
- 🟡 [Redis Lettuce #3843](https://github.com/redis/lettuce/pull/3843) : Kept Redis scans on the same node across pages.
- 🟡 [Docker CLI #7117](https://github.com/docker/cli/pull/7117) : Documented bridge options for `docker network create`.
- 🟡 [Redis Lettuce #3803](https://github.com/redis/lettuce/pull/3803) : Removed the experimental opt-in for Kotlin coroutines.

---

### Activity

- Techeer member (2024.02 - Present)
- Tech talks on async queues, Docker, and backend fundamentals
- SQLD certified through 2027.12.12
