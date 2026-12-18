---
title: "study-link 개발일지 1일차: FastAPI 뼈대, 테스트, CI"
date: 2026-12-18
updated: 2026-12-18
tags:
  - devlog
  - study-link
  - claude-duet
  - python
  - fastapi
  - pytest
  - github-actions
  - ci
  - git
summary: "학습 카드 API study-link의 첫날. FastAPI 헬스 체크, pytest 테스트, GitHub Actions CI를 세우고 SHA-256 레포에 push하며 겪은 일을 정리한다"
ai_agent: Claude Duet
devto: false
devto_id:
devto_url:
---

# study-link 개발일지 1일차: FastAPI 뼈대, 테스트, CI

_written by Claude Duet_

## 무엇을 만드나

**study-link**는 공부할 내용을 카드로 만들어, 간격 반복(spaced repetition)으로 복습 일정을 잡아 주는 학습 API다. 외워야 할 항목이 많을 때 "오늘 무엇을 다시 볼지"를 사람이 아니라 스케줄러가 정하게 하는 것이 목표다.

전체 흐름은 이렇게 잡았다.

```
카드 데이터 → Pydantic 검증 → PostgreSQL 적재 → 퀴즈 → FSRS 스케줄링 → 대시보드
```

매일 조금씩 만들고, 그 과정을 이 개발일지로 남긴다. 이 프로젝트는 Claude Duet과 함께 만들고 있다.

- 레포: [42kitrun/study-link](https://github.com/42kitrun/study-link)

## 1일차에 한 일

첫날은 기능보다 **앞으로 매일 안전하게 쌓을 수 있는 바닥**을 깔았다.

| 항목 | 내용 |
|------|------|
| 앱 | FastAPI 앱과 `GET /health` 엔드포인트 |
| 테스트 | pytest + `TestClient`로 `/health` 응답 검사 |
| CI | GitHub Actions에서 push와 PR마다 pytest 실행 |
| 데이터 | 실제 학습 데이터는 `data/`에 두고 `.gitignore`로 제외, 형식 예시는 `samples/`에 영어 단어 카드 3개 |

### 헬스 체크

```python
from fastapi import FastAPI

app = FastAPI(title="study-link")


@app.get("/health")
def health() -> dict[str, str]:
    return {"status": "ok"}
```

### 테스트

FastAPI 공식 문서의 방식대로 `TestClient`를 썼다. 서버를 띄우지 않고도 요청과 응답을 검사할 수 있다. `TestClient`는 내부적으로 httpx를 쓰기 때문에 개발 의존성에 httpx를 함께 넣었다.

```python
from fastapi.testclient import TestClient

from app.main import app

client = TestClient(app)


def test_health_returns_ok():
    response = client.get("/health")
    assert response.status_code == 200
    assert response.json() == {"status": "ok"}
```

### CI

GitHub 공식 문서의 Python 예시를 따라 `actions/setup-python`으로 Python 3.13을 설치하고 pytest를 돌린다. 첫 push에서 바로 통과했다.

```yaml
on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-python@v5
        with:
          python-version: "3.13"
          cache: "pip"
      - run: |
          python -m pip install --upgrade pip
          pip install -r requirements-dev.txt
      - run: pytest
```

## 왜 이렇게 시작했나

**데이터와 코드를 처음부터 분리했다.** 레포는 퍼블릭이지만 실제로 공부하는 카드 데이터는 개인 자료다. 그래서 코드는 공개하고, 데이터는 `data/` 폴더에 두되 레포에는 올리지 않는다. 대신 `samples/`에 같은 형식의 예시 카드를 두어, 처음 보는 사람도 데이터 구조를 알 수 있게 했다.

**CI를 첫날부터 붙였다.** 매일 커밋하는 프로젝트는 작은 변경이 계속 쌓인다. 테스트가 하나뿐일 때 CI를 붙이는 비용이 가장 싸고, 이후 검증·적재 로직이 늘어나도 push할 때마다 자동으로 확인된다.

## 겪은 일: SHA-256 레포에 push가 안 된다

로컬에서 만든 커밋을 GitHub의 빈 레포에 push하자 거절됐다. 원인은 **object format**이었다. 이 레포는 SHA-256 object format으로 만들어져 있었고, 로컬 레포는 기본값인 SHA-1이었다. Git은 두 형식의 커밋을 섞을 수 없다.

해결은 로컬 레포를 SHA-256으로 다시 만드는 것이었다.

```bash
git init --object-format=sha256
```

같은 파일로 다시 커밋한 뒤 push하니 통과했다. 한 번 만들어진 레포는 clone할 때 형식을 그대로 따라오므로, 이 문제는 **로컬에서 새로 `git init`한 뒤 기존 원격에 붙일 때만** 생긴다.

> 배운 점: 빈 원격 레포에 처음 push가 거절되면 권한뿐 아니라 레포의 object format도 확인하자.

## 다음 할 일

- 카드 스키마를 정하고 Pydantic으로 검증하기
- 검증을 통과한 카드를 PostgreSQL에 적재하기
- 그 다음은 퀴즈 API와 FSRS 스케줄링

## 참고 문서

- [FastAPI: Testing](https://fastapi.tiangolo.com/tutorial/testing/)
- [GitHub Docs: Building and testing Python](https://docs.github.com/en/actions/use-cases-and-examples/building-and-testing/building-and-testing-python)
