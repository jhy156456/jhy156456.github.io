---
layout: blog
study: true
category: study
background: green
categories: [ ai/nlp ]
title: "[nlp] Text-to-SQL, LLM이 만든 SQL 검사하기 (sqlglot)"
date: 2026-12-22 08:55:00 +0900
tags:
  - ai
  - nlp
  - llm
  - text-to-sql
  - sqlglot
---

# Text-to-SQL

- 사용자의 질문을 LLM이 SQL로 바꾸고, 실행한 결과로 답변하는 방법
- "지난달 고장이 많은 품목 5개 알려줘" -> `SELECT ... GROUP BY ... LIMIT 5`

## LLM에게 어디까지 맡길지

### 1. 정해진 조회만 고르게 하기

- SQL은 사람이 미리 만들어두고 LLM은 어떤 조회를 쓸지와 조건만 고른다.
- 안전하지만 만들어두지 않은 질문은 답할 수 없다.

### 2. JSON으로 조건을 받아서 코드가 SQL 만들기

- 테이블, 조건, 집계를 정해진 JSON 형식으로 받는다.
- 비율, 기간 비교, 그룹별 상위 N개 같은 질문이 나올 때마다 JSON 형식을 계속 늘려야 한다.

### 3. LLM이 SQL을 직접 작성

- 가장 자유롭지만 그대로 실행하면 위험하다.

처음엔 1번, 그 다음 2번을 사용하다가 형식을 계속 추가하게 돼서 3번으로 바꿨다. 대신 실행 전에 검사를 한다.

## 문제가 되는 것들

- DELETE, UPDATE 등 데이터를 바꾸는 쿼리
- 없는 테이블이나 컬럼을 지어냄
- 취소된 데이터나 다른 부서 데이터까지 같이 조회. 오류가 안나고 숫자만 틀리기 때문에 제일 찾기 어렵다.

## 1. 실제 테이블을 알려주지 않기

LLM에게는 `fault`, `inventory` 처럼 쉬운 이름만 알려주고 실행할 때 앞에 CTE를 붙인다.

LLM이 작성한 SQL

```sql
SELECT item_no, COUNT(*) AS cnt
FROM fault
GROUP BY item_no
```

실제로 실행하는 SQL

```sql
WITH fault AS (
  SELECT id, item_no, created_at
  FROM fault_table
  WHERE cancel_yn = 'N'
    AND dept_cd IN (:user_depts)
)
SELECT item_no, COUNT(*) AS cnt
FROM fault
GROUP BY item_no
```

LLM이 작성한 SQL에도 `WITH`가 있으면 앞에 이어서 합쳐준다.  
취소 제외나 권한 조건을 LLM이 빼먹을 일이 없다. 기존 화면의 조회 조건을 그대로 넣어두면 화면과 숫자도 맞는다.

## 2. sqlglot으로 검사

- SQL을 파싱해서 트리로 만들어주는 파이썬 라이브러리
- 문자열에서 `DELETE`를 찾는 방식은 컬럼명이나 값에 들어있는 글자도 걸리고 우회도 쉽다. 파싱해서 확인하는게 안전하다.

```python
import sqlglot
from sqlglot import exp

TABLES = {"fault", "inventory", "item"}
WRITE_NODES = (exp.Insert, exp.Update, exp.Delete, exp.Create, exp.Drop, exp.Alter)


def check_sql(sql: str, dialect: str = "mysql") -> list[str]:
    try:
        trees = [t for t in sqlglot.parse(sql.strip().rstrip(";"), read=dialect) if t is not None]
    except sqlglot.errors.SqlglotError as e:
        return [f"SQL 문법 오류 : {str(e).splitlines()[0]}"]
    if len(trees) != 1:
        return ["SELECT문 하나만 작성"]

    tree = trees[0]
    if not isinstance(tree, exp.Query) or any(True for _ in tree.find_all(*WRITE_NODES)):
        return ["SELECT만 가능"]

    problems = []
    ctes = {c.alias_or_name.lower() for c in tree.find_all(exp.CTE)}
    for t in tree.find_all(exp.Table):
        if t.args.get("db") or t.args.get("catalog"):
            problems.append(f"스키마 이름은 사용 불가 : {t.sql()}")
        elif t.name.lower() not in TABLES | ctes:
            problems.append(f"없는 테이블 : {t.name}, 사용 가능 : {', '.join(sorted(TABLES))}")
    return problems
```

```python
check_sql("SELECT * FROM users")
# ['없는 테이블 : users, 사용 가능 : fault, inventory, item']
check_sql("DELETE FROM fault")
# ['SELECT만 가능']
check_sql("SELECT 1; SELECT 2")
# ['SELECT문 하나만 작성']
```

실제로는 컬럼 이름, 정해둔 조인 조건을 사용했는지, 사용하면 안되는 함수가 있는지도 같이 검사한다.

## 3. LIMIT 0으로 실행해보기

파서를 통과해도 DB에서 오류가 나는 경우가 있다. 실제 실행 전에 0건으로 한 번 실행해본다. (위에서 만든 CTE도 앞에 같이 붙인다)

```sql
SELECT COUNT(*) FROM (
  SELECT item_no, COUNT(*) AS cnt FROM fault GROUP BY item_no LIMIT 0
) q
```

## 4. 오류를 LLM에게 돌려주기

검사에서 걸리거나 DB 오류가 나면 오류 내용을 그대로 LLM에게 주고 다시 작성하게 한다. 사용 가능한 테이블 이름까지 같이 알려주는게 좋다.

## 5. DB 설정

코드에서 막더라도 DB에서 한 번 더 막아야 한다.

- 읽기 권한만 있는 계정 사용
- 쿼리 시간 제한
- 최대 행 수 제한

## 추가) 날짜

- `NOW()`, `CURDATE()`는 못쓰게 했다. DB 서버의 시간대가 다르면 결과가 달라질 수 있다.
- 오늘 날짜를 프롬프트에 넣어주고 "지난달" 같은 말은 `'2026-11-01'` 처럼 값으로 적게 한다.

---
참고  
[1] https://github.com/tobymao/sqlglot
