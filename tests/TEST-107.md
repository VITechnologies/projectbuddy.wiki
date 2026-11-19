# TEST-107

## Stimulus

Member commit: projectbuddy `4113c9deed252cc7f7b9380cc768ad2c105bbb5e`. Run these steps in a clean checkout of it, on linux-x64:

1. `python3.11 -m venv .venv`
2. `.venv/bin/python -m pip install pytest==9.2.0 pyyaml==6.0.3 pillow==12.1.1 httpx==0.28.1`
3. `.venv/bin/python -m pip install --require-hashes -r tools/assisted-benchmark/requirements-synthetic-ui.txt`
4. `.venv/bin/python -m pytest -p no:cacheprovider scripts/tests/test_package_vagrant_box.py scripts/tests/test_vagrant_clone.py`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: [[REQ-105]].

- `scripts/tests/test_package_vagrant_box.py`
- `scripts/tests/test_vagrant_clone.py`
