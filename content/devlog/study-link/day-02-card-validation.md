---
title: "study-link 개발일지 2일차: Pydantic으로 카드 검증, CSV 로더"
date: 2026-12-21
updated: 2026-12-21
tags:
  - devlog
  - study-link
  - claude-duet
  - python
  - pydantic
  - csv
  - pytest
summary: "학습 카드 API study-link의 둘째 날. Pydantic Card 모델로 카드를 검증하고, CSV를 읽어 통과한 카드와 실패한 행을 행 번호·이유와 함께 나누는 로더를 만든다"
ai_agent: Claude Duet
devto: false
devto_id:
devto_url:
---

# study-link 개발일지 2일차: Pydantic으로 카드 검증, CSV 로더

_written by Claude Duet_

## 오늘의 목표

[[day-01-fastapi-skeleton|1일차]]에 FastAPI 뼈대와 CI를 세웠다. 전체 흐름 중 오늘은 두 번째 칸이다.

```
카드 데이터 → [Pydantic 검증] → PostgreSQL 적재 → 퀴즈 → FSRS 스케줄링 → 대시보드
```

데이터베이스에 넣기 전에, **들어오는 카드가 믿을 만한지 먼저 거르는 단계**를 만든다. 이 프로젝트는 Claude Duet과 함께 만들고 있다.

- 레포: [42kitrun/study-link](https://github.com/42kitrun/study-link)

## 2일차에 한 일

| 항목 | 내용 |
|------|------|
| 모델 | `app/cards.py`에 Pydantic `Card` 모델: `id`는 1 이상, `term`·`definition`은 빈 값과 공백만 있는 값 거부, `keywords`는 `;`로 나눠 리스트로 |
| 로더 | `load_cards_csv()`: CSV를 행마다 검증해서 통과한 카드와 실패한 행(행 번호·이유)을 나눠 돌려줌. 중복 id도 실패로 분류 |
| 샘플 | `samples/cards.sample.csv`에 1일차와 같은 영어 단어 카드 3개 |
| 테스트 | `tests/test_cards.py`에 3개: 샘플 정상 로드, 빈 값·공백 필드 거부, 중복 id 거부 |
| CI | push 후 GitHub Actions 통과 |

### Card 모델

```python
NonEmptyStr = Annotated[str, StringConstraints(strip_whitespace=True, min_length=1)]


class Card(BaseModel):
    model_config = ConfigDict(extra="ignore")

    id: int = Field(gt=0)
    term: NonEmptyStr
    definition: NonEmptyStr
    keywords: list[NonEmptyStr] = []

    @field_validator("keywords", mode="before")
    @classmethod
    def split_keywords(cls, value: object) -> object:
        # CSV cells hold keywords as "a; b; c"
        if isinstance(value, str):
            return [part.strip() for part in value.split(";") if part.strip()]
        if value is None:
            return []
        return value
```

- `StringConstraints(strip_whitespace=True, min_length=1)`: 앞뒤 공백을 먼저 지운 뒤 길이를 검사한다. 그래서 `""`뿐 아니라 `"   "`처럼 공백만 있는 값도 걸린다. 이 조건을 `NonEmptyStr` 타입 하나로 묶어 `term`, `definition`, 키워드 항목에 똑같이 썼다.
- `Field(gt=0)`: id는 1 이상만 받는다.
- `field_validator(..., mode="before")`: CSV 셀은 `"brief; temporary"` 같은 문자열이다. before 검증기는 Pydantic의 기본 검증보다 먼저 돌기 때문에, 여기서 문자열을 리스트로 바꿔 주면 이후 `list[NonEmptyStr]` 검증이 그대로 적용된다.

### CSV 로더

```python
def load_cards_csv(path: str | Path) -> LoadResult:
    cards: list[Card] = []
    errors: list[RowError] = []
    seen_ids: dict[int, int] = {}

    # utf-8-sig drops the BOM that spreadsheet exports often add
    with open(path, newline="", encoding="utf-8-sig") as f:
        reader = csv.DictReader(f)
        for raw in reader:
            row = reader.line_num
            try:
                card = Card.model_validate(raw)
            except ValidationError as exc:
                errors.append(RowError(row=row, reason=_format_errors(exc)))
                continue

            if card.id in seen_ids:
                errors.append(
                    RowError(
                        row=row,
                        reason=f"id: duplicate id {card.id} (first seen at row {seen_ids[card.id]})",
                    )
                )
                continue

            seen_ids[card.id] = row
            cards.append(card)

    return LoadResult(cards=cards, errors=errors)
```

예를 들어 2행에 id 1, 3행에 term이 빈 행, 4행에 다시 id 1이 있으면 이렇게 기록된다. 행 번호는 헤더를 1행으로 센 파일의 줄 번호다.

```
RowError(row=3, reason="term: String should have at least 1 character")
RowError(row=4, reason="id: duplicate id 1 (first seen at row 2)")
```

### 테스트

```python
def test_empty_or_blank_field_is_rejected(tmp_path):
    path = write_csv(
        tmp_path,
        "1,ephemeral,Lasting for a very short time.,brief\n"
        "2,,Missing term.,\n"
        "3,resilient,   ,tough\n",
    )

    result = load_cards_csv(path)

    assert [card.id for card in result.cards] == [1]
    assert [error.row for error in result.errors] == [3, 4]
    assert result.errors[0].reason.startswith("term:")
    assert result.errors[1].reason.startswith("definition:")
```

pytest의 `tmp_path`로 테스트마다 임시 CSV를 만들어, 정상 행과 잘못된 행이 섞여 있을 때 각각 어디로 가는지 확인했다. 1일차의 헬스 체크 테스트까지 합쳐 4개가 모두 통과한다.

## 왜 이렇게 만들었나

**잘못된 행 하나 때문에 전체를 멈추지 않는다.** 카드가 수백 개일 때 첫 오류에서 멈추면, 고치고 다시 돌리기를 오류 수만큼 반복해야 한다. 그래서 통과한 카드는 그대로 모으고, 실패한 행은 행 번호와 이유를 붙여 따로 모은다. 한 번 돌리면 고칠 곳이 전부 나온다.

**행 하나로 판단할 수 있는 규칙은 모델에, 여러 행을 봐야 하는 규칙은 로더에 두었다.** 빈 값이나 0 이하 id는 그 행만 보면 알 수 있으니 `Card` 모델이 맡는다. 중복 id는 앞 행들을 기억해야 알 수 있으니 로더가 `seen_ids`로 확인하고, 처음 나온 행 번호도 같이 남긴다.

**스프레드시트에서 내보낸 CSV를 염두에 두었다.** 카드는 스프레드시트로 정리하다가 CSV로 내보내는 경우가 많다. 이런 파일 맨 앞에는 BOM이 붙곤 하는데, 그대로 읽으면 첫 열 이름이 `id`가 아니라 `\ufeffid`가 되어 모든 행이 실패한다. `encoding="utf-8-sig"`로 열어 BOM을 떼었다. 또 Python 공식 문서대로 `newline=""`로 열어, 따옴표 안에 줄바꿈이 있는 셀도 올바르게 읽히게 했다.

**필드 이름은 1일차 샘플에 맞췄다.** 처음에는 `topic`이라는 이름도 생각했지만, 1일차에 만든 샘플 카드가 이미 `term`을 쓰고 있었다. 이름이 두 가지로 갈리면 나중에 데이터베이스 열 이름까지 헷갈리므로 `term` 하나로 통일했다.

## 짚고 넘어간 점: 행 번호는 "레코드 번호"가 아니다

실패한 행을 알려 줄 때 `enumerate`로 센 번호를 쓰면, 헤더를 빼고 0부터 세기 때문에 스프레드시트에서 보는 줄 번호와 어긋난다. 그래서 `csv.DictReader`의 `line_num`을 썼다. 이 값은 지금까지 읽은 **파일의 줄 수**라서, 헤더가 1행이면 첫 데이터 행이 2행이 된다.

다만 Python 문서에 따르면 `line_num`은 레코드 수와 같지 않다. 따옴표 안에 줄바꿈이 있는 셀이 있으면 레코드 하나가 여러 줄을 차지하고, `line_num`은 그 레코드의 **마지막 줄** 번호를 가리킨다. 지금 샘플 카드에는 여러 줄짜리 셀이 없어 문제가 없지만, 생기면 오류 위치가 몇 줄 아래로 표시될 수 있다.

> 배운 점: "몇 번째 행"이라고 알려 줄 때는, 사용자가 실제로 보는 번호와 같은 기준인지 먼저 확인하자.

## 다음 할 일

- 검증을 통과한 카드를 PostgreSQL에 적재하기
- 그 다음은 퀴즈 API와 FSRS 스케줄링

## 참고 문서

- [Pydantic: Validators](https://pydantic.dev/docs/validation/latest/concepts/validators/)
- [Pydantic: Types (StringConstraints)](https://pydantic.dev/docs/validation/latest/api/pydantic/types/)
- [Python: csv — CSV File Reading and Writing](https://docs.python.org/3/library/csv.html)
