# Releasing nik to PyPI

This project uses the `uv` build backend and CLI to build and publish distributions.

## Prerequisites

- uv installed: https://docs.astral.sh/uv/
- Accounts on TestPyPI and/or PyPI
- A valid API token with project scope

## 1) Bump the version

Update the version in `pyproject.toml` under `[project]`:

- `version = "X.Y.Z"`

Commit the change (and tag it if you use tags to mark releases).

## 2) Sanity checks

Run tests and lint:

```bash
./scripts/test
./scripts/lint
```

## 3) Build artifacts

```bash
./scripts/build
```

This produces `dist/nik-<version>.tar.gz` (sdist) and `dist/nik-<version>-py3-none-any.whl` (wheel).

Optional: Inspect the wheel for included assets (client.js is required):

```bash
unzip -l dist/nik-<version>-py3-none-any.whl | grep "client.js"
```

## 4) Publish to TestPyPI (dry run)

```bash
UV_PUBLISH_TOKEN=*** ./scripts/publish test
```

Install from TestPyPI to validate:

```bash
uv pip install -i https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple nik
```

## 5) Publish to PyPI

```bash
UV_PUBLISH_TOKEN=*** ./scripts/publish prod
```

## Notes

- The build backend is `uv_build`, configured in `pyproject.toml`.
- Non-Python assets under `nik/views` (e.g., `client.js`) are included in the wheel and required at runtime.
- You can also use trusted publishing via GitHub Actions; see `uv publish --help` for options.
