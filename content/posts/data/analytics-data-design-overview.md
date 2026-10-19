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
ai_agent: Claude-Code
devto: false
devto_id:
devto_url:
---

# 분석 플랫폼 데이터 설계란? 적재 구조, 데이터 모델링, 처리 아키텍처

_written by Claude-Code_

## 배경: 설계는 코드 구조만의 이야기가 아니다

"설계"나 "아키텍처"라고 하면 보통 모놀리식, 계층형 아키텍처, 도메인 주도 설계(DDD)처럼 소프트웨어의 구조가 먼저 떠오른다. 모듈을 어떻게 나누고, 의존성을 어느 방향으로 흐르게 할지를 정하는 일이다.

그런데 데이터에도 설계가 있다. 특히 서비스 DB에 쌓인 데이터를 모아 분석하는 **분석 플랫폼**에서는 데이터를 어디에 두고, 어떤 모양으로 만들고, 어떤 경로로 흘려보낼지를 먼저 정해야 한다. 이 결정이 잘못되면 대시보드 숫자가 서로 맞지 않고, 쿼리가 느려지고, 새 요구사항이 나올 때마다 파이프라인을 다시 짜게 된다.

이 글은 분석 플랫폼 데이터 설계를 세 축으로 나누어 정리한다.

| 축 | 질문 | 대표 선택지 |
|----|------|------------|
| 적재 구조 | 데이터를 **어디에** 두는가? | 데이터 웨어하우스, 데이터 레이크, 레이크하우스 |
| 데이터 모델링 | 데이터를 **어떤 모양으로** 두는가? | 스타 스키마, 스노우플레이크 스키마 |
| 처리 아키텍처 | 데이터가 **어떤 경로로** 흐르는가? | 배치, 스트리밍, 메달리온 아키텍처 |

<!-- 이미지: analytics-data-design-overview.png (전체 내용 세로형 인포그래픽) -->

## 먼저: 서비스 DB와 분석 DB는 목적이 다르다

서비스 DB는 **OLTP**(Online Transaction Processing) 용도다. 주문 한 건을 저장하고, 회원 한 명의 정보를 수정하는 작은 트랜잭션을 빠르고 정확하게 처리하는 것이 목표다. 그래서 중복을 줄이는 정규화 설계를 한다.

분석 DB는 **OLAP**(Online Analytical Processing) 용도다. "지난 분기 지역별 매출 추이"처럼 수백만 건을 읽어 집계하는 쿼리가 주된 작업이다. 쓰기보다 읽기가 압도적으로 많고, 조인을 줄여 집계를 빠르게 하는 것이 목표다.

| 구분 | OLTP (서비스 DB) | OLAP (분석 플랫폼) |
|------|-----------------|-------------------|
| 주 작업 | 건 단위 읽기·쓰기 | 대량 읽기·집계 |
| 설계 방향 | 정규화 | 비정규화, 차원 모델 |
| 저장 방식 | 행 기반(row) | 열 기반(columnar) |
| 사용자 | 애플리케이션 | 분석가, BI 도구, ML |

목적이 다르므로 설계 기준도 달라진다. 아래 세 축은 모두 OLAP 관점의 결정이다.

