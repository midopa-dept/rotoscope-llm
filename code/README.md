# 코드

단마다 폴더 하나를 둔다. 폴더마다 따로 고정한 Python 환경을 쓴다.

```
code/
  s1/            # 단 이름(소문자)
    pyproject.toml
    uv.lock
    README.md    # 무엇을 하는 코드인지, 어느 글이 쓰는지, 돌리는 명령
    *.py
    tests/
```

## 돌리는 법

[uv](https://docs.astral.sh/uv/)가 있으면 단 폴더에서 바로 돈다.

```bash
cd code/s1
uv sync
uv run python <스크립트>.py
uv run pytest
```

## 약속

- 글의 "관찰" 절에 나온 숫자는 그 단 폴더의 코드로 다시 낼 수 있어야 한다.
- 모델 가중치·데이터셋·실행 결과물은 올리지 않는다. 필요한 것은 받는 법(공개 출처와 판)을 README 에 적는다.
- 5MB 넘는 파일은 올리지 않는다.
- 아직 코드가 있는 단은 없다.
