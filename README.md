# UNITTEST_Pytest
# Unit Testing with Pytest

This project uses **pytest** for unit testing to verify that individual functions and modules behave as expected. Unit tests help ensure code correctness, improve reliability, and make future changes easier by quickly detecting regressions.

## Requirements

* Python 3.x
* pytest

Install pytest using:

```bash
pip install pytest
```

## Running Tests

To execute all unit tests, run:

```bash
pytest
```

For more detailed output:

```bash
pytest -v
```

## Test Structure

* Test files follow the naming convention `test_*.py`.
* Each test function starts with `test_`.
* Assertions are written using Python's built-in `assert` statement.

## Example

```python
def add(a, b):
    return a + b

def test_add():
    assert add(2, 3) == 5
```

## Benefits

* Automated verification of code functionality.
* Early detection of bugs and regressions.
* Improved code quality and maintainability.
* Easy integration with CI/CD pipelines.
