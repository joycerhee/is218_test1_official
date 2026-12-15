# IS 218 Test 1: Calculator Package

Name: Joyce Rhee

## Purpose

This project delivers a small Python calculator package with addition and subtraction that another developer can install and test.

## Setup

From the repository root on macOS:

```bash
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pytest --version
```

## Run the tests

Student tests only:

```bash
python -m pytest
```

Student tests plus the supplied acceptance checks:

```bash
python -m pytest tests checks -v
```

## Environment

`requirements.txt` is committed so anyone can recreate the exact same dependencies, while `.venv` is ignored because it is a large, machine-specific folder that each developer generates locally.

## Issues

1. [Set up a reproducible Python project](https://github.com/joycerhee/is218_test1_official/issues/1)
2. [Implement and test addition](https://github.com/joycerhee/is218_test1_official/issues/2)
3. [Implement and test subtraction](https://github.com/joycerhee/is218_test1_official/issues/3)
4. [Document, verify, and deliver](https://github.com/joycerhee/is218_test1_official/issues/4)

## One assertion explained

In `test_subtract_negative_result`, the inputs are `3` and `5` and the expected result is `-2`. The line `assert subtract(3, 5) == -2` calls my function and checks that it returns the first number minus the second. If the function subtracted in the wrong order or returned an absolute value, it would return `2`, and the assertion would fail.