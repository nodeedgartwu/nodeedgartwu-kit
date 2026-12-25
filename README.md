# nodeedgartwu-kit

Validate JSON files and print a normalized form.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m nodeedgartwu_kit.cli --help
```

```python
from nodeedgartwu_kit.core import NodeedgartwuTool

tool = NodeedgartwuTool()
print(tool)
```

## Layout

```
nodeedgartwu_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 nodeedgartwu
