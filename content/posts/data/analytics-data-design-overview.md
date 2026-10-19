---
title: 분석 플랫폼 데이터 설계란? 적재 구조, 데이터 모델링, 처리 아키텍처
date: 2026-10-19
updated: 2026-10-19
tags:
  - data-architecture
  - data-modeling
  - data-engineering
  - data-warehouse
  - data-lake
  - lakehouse
  - star-schema
  - snowflake-schema
  - dimensional-modeling
  - medallion-architecture
  - batch-processing
  - stream-processing
  - lambda-architecture
  - kappa-architecture
  - cdc
  - elt
  - olap
summary: "분석 플랫폼 데이터 설계의 세 축인 적재 구조, 데이터 모델링, 처리 아키텍처의 개념과 선택 기준을 정리한다"
ai_agent: Claude-Code, ChatGPT
devto: false
devto_id:
devto_url:
---

# 분석 플랫폼 데이터 설계란? 적재 구조, 데이터 모델링, 처리 아키텍처

_written by Claude-Code, ChatGPT_

## 배경: 설계는 코드 구조만의 이야기가 아니다

"설계"나 "아키텍처"라고 하면 보통 모놀리식, 계층형 아키텍처, 도메인 주도 설계(DDD) 같은 소프트웨어 구조가 먼저 떠오른다. 모듈을 어떻게 나누고 의존성을 어느 방향으로 둘지 정하는 일이다.

데이터에도 설계가 있다. 서비스 DB에 쌓인 데이터를 모아 분석하는 **분석 플랫폼**에서는 데이터를 어디에 두고, 어떤 모양으로 만들고, 어떤 경로로 흘려보낼지를 먼저 정해야 한다. 이 결정을 잘못하면 대시보드마다 숫자가 다르게 나오고, 쿼리가 느려지고, 요구사항이 바뀔 때마다 파이프라인을 다시 짜게 된다.

이 글은 분석 플랫폼의 데이터 아키텍처를 세 축으로 나누어 정리한다.

| 축 | 질문 | 대표 선택지 |
|----|------|------------|
| 적재 구조 | 데이터를 **어디에** 두는가? | 데이터 웨어하우스, 데이터 레이크, 레이크하우스 |
| 데이터 모델링 | 데이터를 **어떤 모양으로** 두는가? | 스타 스키마, 스노우플레이크 스키마 |
| 처리 아키텍처 | 데이터가 **어떤 경로로** 흐르는가? | 배치, 스트리밍, 메달리온 아키텍처 |

아래 그림은 글 전체를 한 장으로 요약한 것이다. 위에서부터 OLTP와 OLAP의 차이, ① 적재 구조, ② 데이터 모델링, ③ 처리 아키텍처, ④ 세 축을 조합한 예시가 이어진다. 본문도 같은 순서로 진행한다.

![데이터 아키텍처의 세 가지 축 — 적재 구조, 데이터 모델링, 처리 아키텍처|800](/assets/posts/data/analytics-data-design-overview/analytics-data-design-three-axes.png)

## 먼저: 서비스 DB와 분석 DB는 목적이 다르다

서비스 DB는 **OLTP**(Online Transaction Processing) 용도다. 주문 한 건 저장, 회원 정보 수정처럼 작은 트랜잭션을 빠르고 정확하게 처리하는 것이 목표다. 그래서 중복을 줄이는 정규화 설계를 한다.

분석 DB는 **OLAP**(Online Analytical Processing) 용도다. "지난 분기 지역별 매출 추이"처럼 수백만 건을 읽어 집계하는 쿼리가 주된 작업이다. 읽기 위주이고, 많은 행을 빠르게 집계하는 것이 목표다.

| 구분 | OLTP (서비스 DB) | OLAP (분석 플랫폼) |
|------|-----------------|-------------------|
| 주 작업 | 건 단위 읽기·쓰기 | 대량 읽기·집계 |
| 설계 방향 | 정규화 | 비정규화, 차원 모델 |
| 저장 방식 | 주로 행 기반(row) | 주로 열 기반(columnar) |
| 사용자 | 애플리케이션 | 분석가, BI 도구, ML |

목적이 다르면 설계 기준도 다르다. 이 글에서 다루는 세 축은 모두 OLAP 쪽의 결정이다.

## 1. 적재 구조: 데이터를 어디에 두는가

### 데이터 웨어하우스 (Data Warehouse)

정제된 정형 데이터를 테이블로 저장하는 분석 전용 DB다. 데이터를 넣기 전에 스키마를 정하는 **schema-on-write** 방식을 쓴다. SQL로 바로 집계하고 BI 도구와 연결하기 좋지만, 로그 원본이나 이미지 같은 비정형 데이터를 파일 그대로 보관하는 용도에는 맞지 않는다. Snowflake, BigQuery, Amazon Redshift가 대표적이다.

### 데이터 레이크 (Data Lake)

S3 같은 오브젝트 스토리지에 원본 데이터를 형태 그대로 저장한다. 로그, JSON, 이미지까지 담을 수 있고, 대용량을 저렴하게 보관할 수 있다. 스키마는 읽을 때 해석하는 **schema-on-read** 방식이다. 유연한 대신 관리하지 않으면 무엇이 어디 있는지 모르는 **데이터 늪(data swamp)** 이 되기 쉽고, 트랜잭션과 갱신 처리가 약하다.

### 레이크하우스 (Lakehouse)

데이터 레이크의 유연하고 저렴한 스토리지 위에 웨어하우스식 관리 기능을 얹은 구조다. BI와 ML이 같은 데이터를 함께 쓸 수 있다.

핵심은 Delta Lake, Apache Iceberg, Apache Hudi 같은 **오픈 테이블 포맷**이다. 이 포맷은 데이터 파일 위에 메타데이터 계층을 두어 트랜잭션, 스키마 검증과 변경, 과거 시점 조회(time travel)를 지원한다. 예를 들어 Iceberg는 메타데이터 파일을 원자적으로 교체하는 방식으로 커밋하고, 동시 쓰기는 낙관적 동시성 제어로 처리한다.

| 구분 | 웨어하우스 | 레이크 | 레이크하우스 |
|------|-----------|--------|-------------|
| 데이터 형태 | 정형 중심 (반정형 일부 지원) | 정형·반정형·비정형 | 정형·반정형·비정형 |
| 스키마 | write 시점 | read 시점 | write 시점 검증 지원 |
| 저장소 | 웨어하우스 관리 저장소 | 오브젝트 스토리지 | 오브젝트 스토리지 + 테이블 포맷 |
| 트랜잭션 | 지원 | 파일 단위라 약함 | 테이블 포맷으로 지원 |
| 주 용도 | BI, 리포트 | 원본 보관, ML | BI와 ML을 한 저장소에서 |

**선택 기준**: 정형 데이터 위주로 BI 리포트가 핵심이면 웨어하우스로 충분하다. 비정형 데이터와 ML 워크로드가 함께 있고 오브젝트 스토리지 하나로 통합하고 싶다면 레이크하우스를 검토한다. 레이크만 두는 구조라면 품질 관리와 갱신·삭제 처리를 별도로 해결해야 한다.

## 2. 데이터 모델링: 데이터를 어떤 모양으로 두는가

적재 위치가 정해지면 그 안의 테이블 구조를 정해야 한다. 분석 플랫폼의 대표적인 모델링 방법은 Ralph Kimball이 정리한 **차원 모델링(Dimensional Modeling)** 이다.

### 팩트와 차원

- **팩트 테이블(Fact)**: 측정 대상인 사건을 기록한다. 주문 금액, 수량처럼 집계할 숫자가 들어간다.
- **차원 테이블(Dimension)**: 사건을 설명하는 맥락이다. 고객, 상품, 날짜, 지역처럼 "누가, 무엇을, 언제, 어디서"에 해당한다.

모델링에서 가장 먼저 정할 것은 **그레인(grain)**, 즉 팩트 테이블 한 행이 정확히 무엇을 뜻하는지다. Kimball은 그레인 선언을 차원 설계의 핵심 단계로 본다. 한 행이 "주문 1건"인지 "주문 상품 1개"인지에 따라 집계 결과가 달라진다. 그레인이 모호하면 같은 매출이 두 번 더해질 수 있다.

### 스타 스키마 (Star Schema)

팩트 테이블을 가운데 두고 차원 테이블이 별 모양으로 직접 연결된 구조다. 차원 테이블은 비정규화되어 있어서, 예를 들어 상품 차원 안에 카테고리 이름까지 함께 들어 있다.

```mermaid
erDiagram
    fact_orders }o--|| dim_customer : customer_key
    fact_orders }o--|| dim_product : product_key
    fact_orders }o--|| dim_date : date_key
    fact_orders {
        bigint order_item_id
        int customer_key
        int product_key
        int date_key
        int quantity
        decimal amount
    }
    dim_product {
        int product_key
        string product_name
        string category_name
        string brand_name
    }
```

팩트와 차원 사이의 조인이 한 단계라서 쿼리가 단순하고, 사용자가 구조를 이해하기도 쉽다.

### 스노우플레이크 스키마 (Snowflake Schema)

차원 테이블을 다시 정규화한 구조다. 상품 차원에서 카테고리와 브랜드를 별도 테이블로 분리하면 차원이 눈송이처럼 가지를 뻗는다. 중복이 줄고 차원 값을 한 곳에서 관리할 수 있지만, 조인이 늘어 쿼리가 복잡해진다.

| 구분 | 스타 스키마 | 스노우플레이크 스키마 |
|------|-----------|-------------------|
| 차원 테이블 | 비정규화 | 정규화 |
| 조인 수 | 적음 | 많음 |
| 쿼리 성능 | 유리 | 상대적으로 불리 |
| 저장 공간·중복 | 중복 있음 | 중복 적음 |
| 이해하기 | 쉬움 | 계층을 따라가야 해서 어려움 |

Kimball은 스노우플레이크를 피하라고 권한다. 비즈니스 사용자가 이해하고 탐색하기 어렵고, 쿼리 성능에도 불리할 수 있기 때문이다. 정보 면에서도 손해가 없다. 비정규화한 차원 테이블은 스노우플레이크와 똑같은 정보를 담는다. 따라서 스타 스키마를 기본으로 두고, 차원을 분리할 이유가 분명할 때만 스노우플레이크를 선택한다.

### 변하는 차원 다루기 (SCD)

고객이 서울에서 부산으로 이사하면 과거 주문의 지역은 어디로 집계해야 할까? 이처럼 시간에 따라 천천히 바뀌는 차원을 **SCD(Slowly Changing Dimension)** 라고 한다. 대표적인 처리 방식은 두 가지다.

- **Type 1**: 기존 값을 새 값으로 덮어쓴다. 단순하지만 이력이 사라진다.
- **Type 2**: 바뀐 값으로 새 행을 추가하고 유효 시작일, 유효 종료일, 현재 행 여부를 기록한다. 과거 주문은 이사 전 지역으로, 이후 주문은 새 지역으로 집계된다.

어느 방식을 쓸지는 테이블을 만들기 전, 모델링 단계에서 정해야 한다.

## 3. 처리 아키텍처: 데이터가 어떤 경로로 흐르는가

### 수집: 원천에서 가져오는 방식

처리의 시작은 원천 시스템에서 데이터를 가져오는 일이다. 원천에 따라 수집 경로가 다르다. 외부 서비스 데이터는 **API**를 호출해 가져오고, 로그나 CSV처럼 파일로 떨어지는 데이터는 **파일 적재**로 가져온다. 서비스 DB의 테이블은 다음 세 방식 중 하나로 가져온다.

- **전체 적재(Full Load)**: 매번 테이블 전체를 복사한다. 단순하지만 데이터가 커지면 비효율적이다.
- **증분 적재(Incremental Load)**: `updated_at` 같은 기준 컬럼으로 바뀐 행만 가져온다. 삭제된 행은 감지하기 어렵다.
- **CDC(Change Data Capture)**: DB의 변경 로그를 읽어 행 단위 삽입·수정·삭제를 이벤트로 받는다. 대표 도구인 Debezium은 MySQL에서는 binlog를, PostgreSQL에서는 WAL의 논리적 디코딩(logical decoding)을 읽는다. 처음 시작할 때는 기존 데이터를 스냅샷으로 가져온 뒤 변경분을 이어 받는다.

가져온 데이터를 변환한 뒤 적재하면 **ETL**, 먼저 적재하고 웨어하우스 안에서 변환하면 **ELT**다. dbt는 이미 적재된 데이터를 SQL `select` 문으로 변환하는 도구로, ELT의 T(변환) 단계를 맡는다.

### 배치 처리와 스트리밍 처리

- **배치(Batch)**: 일정 주기로 쌓인 데이터를 한꺼번에 처리한다. 매일 새벽 전날 매출을 집계하는 식이다. 단순하고 재처리가 쉽다. 작업 순서와 스케줄은 Airflow 같은 오케스트레이터로 관리할 수 있다.
- **스트리밍(Streaming)**: 이벤트가 들어오는 즉시 처리한다. 실시간 이상 거래 탐지처럼 지연이 짧아야 할 때 쓴다. Kafka로 이벤트를 받고 Flink나 Spark Structured Streaming으로 처리한다. 상태 관리, 늦게 도착한 이벤트 처리처럼 배치보다 고려할 요소가 많다.

배치와 스트리밍의 관계를 정리한 대표 구조가 두 가지 있다.

- **람다 아키텍처(Lambda)**: Nathan Marz가 제안한 구조다. 전체 데이터로 정확한 결과를 다시 계산하는 배치 계층, 최근 데이터를 빠르게 반영하는 스피드 계층, 배치 결과를 조회할 수 있게 하는 서빙 계층으로 나뉜다. 조회할 때 배치 결과와 실시간 결과를 합친다. 같은 변환 로직을 배치와 스트림 양쪽에 두 번 구현해야 하는 부담이 있다.
- **카파 아키텍처(Kappa)**: Jay Kreps가 2014년 글 "Questioning the Lambda Architecture"에서 대안으로 제시한 구조다. 모든 처리를 스트림 하나로 하고, 입력 로그 전체를 Kafka 등에 보존한다. 로직이 바뀌면 새 스트림 작업이 로그를 처음부터 다시 읽어 새 결과 테이블을 만들고, 따라잡으면 그 테이블로 전환한다.

**선택 기준**: 요구 지연 시간부터 확인한다. 하루나 한 시간 단위 지연이 허용되면 배치로 시작하는 것이 합리적이다. 실시간 요구는 실제로 필요한 지표에만 한정해서 스트리밍을 붙인다.

### 메달리온 아키텍처 (Medallion Architecture)

메달리온 아키텍처는 Databricks가 레이크하우스의 데이터 설계 패턴으로 제시한 방식이다. Bronze → Silver → Gold로 갈수록 데이터의 품질과 구조가 좋아지도록 세 계층을 나눈다. Databricks는 이를 권장 모범 사례로 소개하지만 필수 사항은 아니라고 설명한다.

```mermaid
flowchart TB
    SRC[원천 시스템<br/>서비스 DB, 로그, API] -->|수집| B[Bronze<br/>원본 그대로]
    B -->|정제·중복 제거·타입 변환| S[Silver<br/>검증된 데이터]
    S -->|비즈니스 집계·차원 모델| G[Gold<br/>분석·리포트용]
    G --> BI[BI 대시보드]
    G --> ML[ML 모델]
```

- **Bronze**: 원천 데이터를 원래 형태 그대로, 검증을 최소화해 저장한다. 재처리와 감사(audit)의 기준점이 된다.
- **Silver**: 정제, 검증, 중복 제거, 타입 변환, 조인을 거친 데이터다. 데이터 품질 규칙은 주로 이 계층에서 적용한다.
- **Gold**: 분석, 대시보드, ML에 맞게 집계하거나 필터링한 데이터다. Databricks 문서는 이 계층에서 차원 모델을 구성하는 방식을 소개한다. 앞에서 본 스타 스키마가 여기에 놓인다.

메달리온은 처리 방식(배치·스트리밍)과 별개의 개념이다. Databricks 문서도 Bronze 적재가 배치와 스트리밍을 어떤 조합으로든 쓸 수 있다고 설명한다.

## 4. 세 축은 함께 결정된다: 쇼핑몰 주문 예시

세 축은 따로 고르는 메뉴가 아니고 하나의 설계 안에서 맞물린다. 인포그래픽 ④의 다섯 단계를 쇼핑몰 주문 데이터로 풀면 다음과 같다.

1. **수집**: 주문 DB의 변경 사항을 CDC로 받아 Kafka에 이벤트로 흘린다.
2. **적재**: 레이크하우스(오브젝트 스토리지 + Iceberg 테이블)의 Bronze 계층에 원본을 저장한다.
3. **처리**: 매시간 배치로 Bronze 데이터를 읽어 중복 주문을 제거하고 금액 타입을 맞춰 Silver에 저장한다.
4. **모델링**: Gold 계층에 `fact_orders`와 `dim_customer`, `dim_product`, `dim_date`로 구성된 스타 스키마를 만든다. 고객 주소는 SCD Type 2로 이력을 보존한다.
5. **활용**: BI 도구가 Gold 테이블을 읽어 매출 대시보드를 그린다. 필요하면 [[data/etl-data-mart-reverse-etl|Reverse ETL]]로 현업 도구에 되돌려 보낸다.

## 설계 체크리스트

```
[ ] 분석 대상과 사용자(BI, ML, 현업)를 정의했는가?
[ ] 데이터 형태(정형/비정형)와 규모에 맞는 적재 구조를 골랐는가?
[ ] 팩트 테이블의 그레인을 한 문장으로 설명할 수 있는가?
[ ] 차원을 스타로 둘지, 일부를 분리할지 근거가 있는가?
[ ] 변하는 차원에 SCD 유형을 정했는가?
[ ] 요구 지연 시간에 맞춰 배치/스트리밍을 선택했는가?
[ ] 원천 변경(특히 삭제)을 감지하는 수집 방식을 정했는가?
[ ] 계층(Bronze/Silver/Gold)별 책임과 품질 기준을 나눴는가?
```

## 정리

분석 플랫폼 데이터 설계는 세 가지 질문에 답하는 일이다. 데이터를 **어디에** 둘지는 적재 구조가, **어떤 모양으로** 둘지는 데이터 모델링이, **어떤 경로로** 흘릴지는 처리 아키텍처가 정한다. 계층형 아키텍처나 DDD가 코드의 경계와 흐름을 정하듯이, 데이터 설계는 데이터의 경계와 흐름을 정한다.

이 세 축 위에서 데이터를 믿고 쓰려면 인포그래픽 맨 아래에 놓인 품질, 계보, 거버넌스가 함께 필요하다. 이 부분은 아래 글에서 이어서 다룬다.

## 관련 글

- [[data/data-governance-overview|데이터 거버넌스 — 전체 지형과 왜 필요한가]]
- [[data/data-quality-measurement|데이터 품질 — 측정 방법과 품질 정의서]]
- [[data/data-catalog-lineage|데이터 카탈로그와 계보 — 실무 도구]]
- [[data/etl-data-mart-reverse-etl|Reverse ETL과 Data Mart — 데이터를 현업으로 되돌리는 법]]
- [[architecture/domain-modeling-understanding-domain-before-system|Domain Modeling: 시스템보다 먼저 도메인을 이해하라]]

## 참고 자료

- Kimball Group, [Dimensional Modeling Techniques](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/) (Grain, Snowflaked Dimensions, SCD Type 1·2)
- Databricks, [What is the medallion lakehouse architecture?](https://docs.databricks.com/aws/en/lakehouse/medallion)
- Databricks, [Data Lakehouse](https://www.databricks.com/glossary/data-lakehouse)
- Apache Iceberg, [Reliability](https://iceberg.apache.org/docs/latest/reliability/)
- Delta Lake, [Introduction](https://docs.delta.io/latest/delta-intro.html)
- Apache Hudi, [Overview](https://hudi.apache.org/docs/overview/)
- Debezium, [MySQL Connector](https://debezium.io/documentation/reference/stable/connectors/mysql.html), [PostgreSQL Connector](https://debezium.io/documentation/reference/stable/connectors/postgresql.html)
- dbt, [What is dbt?](https://docs.getdbt.com/docs/introduction)
- Jay Kreps, [Questioning the Lambda Architecture](https://www.oreilly.com/radar/questioning-the-lambda-architecture/) (O'Reilly Radar, 2014)
