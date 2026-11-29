# opd-math-code 소프트웨어 설계

OPD math and code: experiment code


### 실행과 구성

`src/mcopd/__main__.py`, `src/mcopd/cli.py`, `pyproject.toml`, `scripts/prefetch_models.py`, `scripts/run_queue.sh`, `scripts/h100/rl_check.py`, `scripts/h100/run.sh`, `src/mcopd/__init__.py`

### 모듈 연결

| 호출 또는 재노출 모듈 | 참조하는 로컬 모듈 |
|---|---|
| `src/mcopd/__main__.py` | `src/mcopd/cli.py` |
| `src/mcopd/analysis.py` | `src/mcopd/records.py`, `src/mcopd/util.py` |

### 코드에서 찾을 수 있는 동작

| 구현 위치 | 함수 또는 타입 |
|---|---|
| `src/mcopd/cli.py` | `main`, `interrupt` |
| `scripts/h100/rl_check.py` | `pct`, `run_line`, `main` |
| `src/mcopd/analysis.py` | `_eval`, `_metric`, `_item_vector`, `_bootstrap`, `paired_contrast` |

### 변경 검증

관련 검사는 `tests/test_analysis.py`, `tests/test_codeexec.py`, `tests/test_data.py`, `tests/test_gates.py`, `tests/test_lease.py`, `tests/test_queue_e2e.py`, `tests/test_runtime_train.py`에서 확인할 수 있습니다.

### 구성요소 간 처리 흐름

- `src/mcopd/analysis.py:50` · `_bootstrap` → {`_item_vector`, `_eval`}
- `src/mcopd/records.py:58` · `summarize_eval` → {`summarize`}
- `src/mcopd/util.py:28` · `length_group` → {`domain_of`}

### 테스트로 고정한 동작

- test_verdicts_on_synthetic_runs (`tests/test_analysis.py`)
- test_reporting_condition_blocks_support (`tests/test_analysis.py`)
- test_pass_and_fail (`tests/test_codeexec.py`)
- test_timeout (`tests/test_codeexec.py`)

검토 기준 커밋은 `35cea9e540dd1346a08078895173c9fe18e6c43f`입니다.
