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
