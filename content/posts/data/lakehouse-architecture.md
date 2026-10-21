---
title: 레이크하우스란? 개념, 구성 계층, 핵심 기능
date: 2026-10-21
updated: 2026-10-21
tags:
  - lakehouse
  - data-architecture
  - data-lake
  - data-warehouse
  - object-storage
  - parquet
  - open-table-format
  - apache-iceberg
  - delta-lake
  - apache-hudi
  - data-catalog
  - data-governance
  - acid
  - schema-evolution
  - time-travel
  - data-skipping
  - compaction
  - stream-processing
  - unstructured-data
  - embedding
  - vector-database
summary: "레이크하우스의 정의와 등장 배경, 구성 계층, 핵심 기능, 비정형 데이터를 분석에 쓰는 흐름을 정리한다"
ai_agent: Claude-Code, ChatGPT
devto: false
devto_id:
devto_url:
---

# 레이크하우스란? 개념, 구성 계층, 핵심 기능

_written by Claude-Code, ChatGPT_

## 배경

[[data/analytics-data-design-overview|분석 플랫폼 데이터 설계]]에서 데이터 아키텍처를 적재 구조, 데이터 모델링, 처리 아키텍처 세 축으로 나눠 봤다. 이번에는 적재 구조 중 하나인 **레이크하우스**를 따로 다룬다.

요즘 분석 대상은 주문 테이블 같은 정형 데이터만이 아니다. 로그, 문서, 이미지, 음성까지 리포트와 AI에 함께 써야 한다. 이 데이터를 한 저장소에 두고 바로 분석하려고 나온 구조가 레이크하우스다.

아래 그림은 이 글 전체를 한 장으로 정리한 것이다. 본문도 그림의 순서대로 문제점, 정의, 구성 계층, 핵심 기능, 비정형 데이터 활용 순으로 진행한다.

![레이크하우스 개념과 구성 한눈에|800](/assets/posts/data/lakehouse-architecture/lakehouse-overview.png)

## 문제점: 웨어하우스와 레이크의 한계

| 구분 | 데이터 웨어하우스 | 데이터 레이크 |
|------|----------------|--------------|
| 장점 | 트랜잭션, 스키마, 빠른 SQL | 저렴한 저장, 모든 형식 수용 |
| 한계 | 비용이 높고 비정형 데이터에 약하다 | 트랜잭션이 없고 관리가 어렵다 |

웨어하우스는 믿을 수 있지만 비싸고, 레이크는 싸지만 믿기 어렵다. 그래서 둘을 따로 운영하면 레이크에서 웨어하우스로 데이터를 복사하는 파이프라인이 생기고, 같은 데이터가 두 곳에 존재하게 된다. 레이크하우스는 저장소를 하나로 합쳐 이 복사를 없앤다.

## 정의

> 레이크하우스는 저렴한 객체 스토리지에 데이터를 개방형 파일로 저장하고, 그 위에 테이블 포맷과 카탈로그를 얹어 웨어하우스 수준의 신뢰성과 SQL 분석을 제공하는 **데이터 아키텍처**이다.

계보로 보면 `데이터 아키텍처 > 분석용 저장 아키텍처 > 레이크하우스`다. 특정 제품 이름이 아니라 여러 계층을 조합한 구조를 가리킨다.
