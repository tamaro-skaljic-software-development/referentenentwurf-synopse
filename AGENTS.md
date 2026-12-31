# Guidelines for AI Coding Agents

## Methodologies

### Test Driven Development (TDD)

#### Definitions

| Term                      | Meaning                                                                     |
| ------------------------- | --------------------------------------------------------------------------- |
| **Red**                   | Test is collected, runs, and fails on an assertion                          |
| **Green**                 | Test passes after implementation changes                                    |
| **Refactor**              | Code cleanup while tests remain green                                       |
| **Signature change**      | Adding function parameters, class/dataclass fields, or protocol members     |
| **Implementation change** | Modifying function or method bodies                                         |
| **Observable behavior**   | Outputs, return values, or side effects visible through the public API      |

#### Execution Steps

1. Write a test calling the desired public API.
2. Resolve syntax/import errors by signature changes only. No implementation changes.
3. Run the test. Confirm assertion failure.
4. Write minimal implementation code.
5. Run the test. Confirm it passes.
6. Refactor. Confirm tests remain green.

#### Phase Validation Criteria

##### Red Phase

Run `pytest -q`. All conditions must be true:

| Condition         | Validation                                                     |
| ----------------- | -------------------------------------------------------------- |
| Collects          | No syntax/import errors during test collection                 |
| Runs              | Test executes without unexpected exceptions before assertions  |
| Fails             | Assertion fails (e.g., `assert expected == actual`)           |
| API shape only    | Only signatures, class fields, or protocol members changed    |
| Tests behavior    | Assertion checks outputs, not internal state                   |

If any condition is false, fix the test or signatures before proceeding.

| Symptom               | Diagnosis                              | Action                               |
| --------------------- | -------------------------------------- | ------------------------------------ |
| Syntax/import error   | Missing API shape or broken imports    | Add parameters, fields, or imports   |
| Exception before assert | Missing setup or invalid state       | Fix test setup                       |
| Test passes           | Behavior already exists or test is bad | Verify test logic                    |
| Implementation edited | Function body modified                 | Revert implementation changes        |

##### Green Phase

Run `pytest -q`. All conditions must be true:

| Condition              | Validation                          |
| ---------------------- | ----------------------------------- |
| Test passes            | Assertion succeeds                  |
| Implementation minimal | No code beyond what test requires   |
| Test unchanged         | Test file has no modifications      |

Modify implementation to pass the test. Keep the test unchanged.

##### Refactor Phase

Run `pytest -q` after each change. Condition: all tests pass.

#### Example

Goal: Watcher emits one event per file during rapid saves (currently emits multiple).

##### Red

Step 1: Write test calling desired API.

```python
import time


def test_rapid_saves_produce_single_event(tmp_path):
  # Arrange
  config = FileSystemWatcherConfiguration(debounce_milliseconds=100)
  file_system_watcher, receiver = create_file_system_watcher(config)
  watch_path(file_system_watcher, tmp_path)
  target_path = tmp_path / "sample.txt"

  # Act: trigger multiple filesystem writes
  for index in range(10):
    target_path.write_text(f"v{index}", encoding="utf-8")
  time.sleep(0.2)

  # Assert: expect 1 event (will fail when impl added)
  events = collect_all(receiver)
  assert len(events) == 1
```

Step 2: Resolve syntax/import errors (signature changes only).

```python
from dataclasses import dataclass


@dataclass
class FileSystemWatcherConfiguration:
  debounce_milliseconds: int


def create_file_system_watcher(
  config: FileSystemWatcherConfiguration,
) -> tuple[FileSystemWatcher, EventReceiver]:
  raise NotImplementedError  # unchanged behavior
```

Step 3: Run test.

Run: `pytest -q -k rapid_saves` → raises `NotImplementedError` before assertion → Fix: replace with minimal non-raising stub → Run again → fails with `assert len(events) == 1` mismatch (`10 != 1`) → Red confirmed.

##### Green

Implement deduplication using `config.debounce_milliseconds` in `create_file_system_watcher`. Run: `pytest -q -k rapid_saves` → passes → Green confirmed.

##### Refactor

Clean up. Run: `pytest -q` → all pass → Refactor complete.

### Self-Documenting Code

Code must be self-documenting through clear naming:

- **No abbreviations**: Use `InputOutput` not `Io`, `FileSystemWatcher` not `Watcher`, `DirectoryWalker` not `Walk`.
- **Descriptive identifiers**: Names should convey meaning without requiring comments.
- **No redundant comments**: Never document "how" - the code shows that. Only document "what" and "why" when not obvious from the code itself.
- **Remove comments that repeat the code**: A comment like `/// IO error.` above `Io(io::Error)` adds no value.
