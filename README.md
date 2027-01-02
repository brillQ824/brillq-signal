# Test coverage of brillQ Signal

**100.0% of all lines and branches are run by the tests**: 1,882 of 1,882 lines and 654 of 654 branches.

- Commit: [`f538fd7`](https://github.com/brillQ-today/brillq-signal/commit/f538fd7c6959be9e1b93ee097d56df4a43689df6)
- Test run: [number 53301457255](https://github.com/brillQ-today/brillq-signal/actions/runs/53301457255)
- 8 runs counted together: Linux with Python 3.10 to 3.15 · Windows with Python 3.13 · macOS with Python 3.13

| File | Covered | Lines | Branches | Not reached |
|---|--:|--:|--:|---|
| [`brillq_signal/__init__.py`](https://github.com/brillQ-today/brillq-signal/blob/f538fd7c6959be9e1b93ee097d56df4a43689df6/src/brillq_signal/__init__.py) | 100.0% | 8 of 8 | 0 of 0 |  |
| [`brillq_signal/__main__.py`](https://github.com/brillQ-today/brillq-signal/blob/f538fd7c6959be9e1b93ee097d56df4a43689df6/src/brillq_signal/__main__.py) | 100.0% | 4 of 4 | 2 of 2 |  |
| [`brillq_signal/_console.py`](https://github.com/brillQ-today/brillq-signal/blob/f538fd7c6959be9e1b93ee097d56df4a43689df6/src/brillq_signal/_console.py) | 100.0% | 221 of 221 | 62 of 62 |  |
| [`brillq_signal/_stage.py`](https://github.com/brillQ-today/brillq-signal/blob/f538fd7c6959be9e1b93ee097d56df4a43689df6/src/brillq_signal/_stage.py) | 100.0% | 236 of 236 | 62 of 62 |  |
| [`brillq_signal/cli.py`](https://github.com/brillQ-today/brillq-signal/blob/f538fd7c6959be9e1b93ee097d56df4a43689df6/src/brillq_signal/cli.py) | 100.0% | 70 of 70 | 14 of 14 |  |
| [`brillq_signal/content.py`](https://github.com/brillQ-today/brillq-signal/blob/f538fd7c6959be9e1b93ee097d56df4a43689df6/src/brillq_signal/content.py) | 100.0% | 69 of 69 | 40 of 40 |  |
| [`brillq_signal/demo.py`](https://github.com/brillQ-today/brillq-signal/blob/f538fd7c6959be9e1b93ee097d56df4a43689df6/src/brillq_signal/demo.py) | 100.0% | 70 of 70 | 14 of 14 |  |
| [`brillq_signal/files.py`](https://github.com/brillQ-today/brillq-signal/blob/f538fd7c6959be9e1b93ee097d56df4a43689df6/src/brillq_signal/files.py) | 100.0% | 50 of 50 | 14 of 14 |  |
| [`brillq_signal/lint.py`](https://github.com/brillQ-today/brillq-signal/blob/f538fd7c6959be9e1b93ee097d56df4a43689df6/src/brillq_signal/lint.py) | 100.0% | 326 of 326 | 134 of 134 |  |
| [`brillq_signal/meaning.py`](https://github.com/brillQ-today/brillq-signal/blob/f538fd7c6959be9e1b93ee097d56df4a43689df6/src/brillq_signal/meaning.py) | 100.0% | 80 of 80 | 48 of 48 |  |
| [`brillq_signal/otel.py`](https://github.com/brillQ-today/brillq-signal/blob/f538fd7c6959be9e1b93ee097d56df4a43689df6/src/brillq_signal/otel.py) | 100.0% | 76 of 76 | 18 of 18 |  |
| [`brillq_signal/otlp.py`](https://github.com/brillQ-today/brillq-signal/blob/f538fd7c6959be9e1b93ee097d56df4a43689df6/src/brillq_signal/otlp.py) | 100.0% | 277 of 277 | 110 of 110 |  |
| [`brillq_signal/repair.py`](https://github.com/brillQ-today/brillq-signal/blob/f538fd7c6959be9e1b93ee097d56df4a43689df6/src/brillq_signal/repair.py) | 100.0% | 79 of 79 | 30 of 30 |  |
| [`brillq_signal/rules.py`](https://github.com/brillQ-today/brillq-signal/blob/f538fd7c6959be9e1b93ee097d56df4a43689df6/src/brillq_signal/rules.py) | 100.0% | 70 of 70 | 24 of 24 |  |
| [`brillq_signal/spans.py`](https://github.com/brillQ-today/brillq-signal/blob/f538fd7c6959be9e1b93ee097d56df4a43689df6/src/brillq_signal/spans.py) | 100.0% | 87 of 87 | 22 of 22 |  |
| [`brillq_signal/visual.py`](https://github.com/brillQ-today/brillq-signal/blob/f538fd7c6959be9e1b93ee097d56df4a43689df6/src/brillq_signal/visual.py) | 100.0% | 159 of 159 | 60 of 60 |  |

A branch is each way that a condition or a loop can go. The page is written by the [test workflow](https://github.com/brillQ-today/brillq-signal/actions/workflows/ci.yml) after every push to `main`. The same measurement on your machine:

```bash
git clone https://github.com/brillQ-today/brillq-signal && cd brillq-signal
python -m pip install -e . --group test
python -m coverage run -m pytest
python -m coverage combine
python -m coverage report
```
