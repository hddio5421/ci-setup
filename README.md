# ci-setup

Lightweight GitHub Composite Action that combines:

- [`actions/setup-python@v6`](https://github.com/actions/setup-python)
- [`astral-sh/setup-uv@v7`](https://github.com/astral-sh/setup-uv) with GitHub Actions caching enabled
- Optional Traditional Chinese **Noto Sans TC** fonts via [`hddio5421/cjk-fonts@v1`](https://github.com/hddio5421/cjk-fonts)
- Fast `uv pip install --system --python <sys.executable>` (no `pip install --upgrade pip`)

## Usage

### Requirements + CJK Fonts
```yaml
- name: Set up Python, Fonts & Dependencies
  uses: hddio5421/ci-setup@v1
  with:
    python-version: '3.11'
    requirements: requirements.txt
    fonts: 'true'
```

### Requirements + Extra Packages
```yaml
- name: Set up Python, Fonts & Dependencies
  uses: hddio5421/ci-setup@v1
  with:
    python-version: '3.11'
    requirements: requirements.txt
    packages: matplotlib
    fonts: 'true'
```

### Inline Packages Only (no `requirements.txt`)
```yaml
- name: Set up Python, Fonts & Dependencies
  uses: hddio5421/ci-setup@v1
  with:
    python-version: '3.12'
    packages: "'google-auth[requests]==2.38.0' pyarrow==21.0.0 matplotlib==3.10.6"
    fonts: 'true'
    cache-suffix: macd-daily-py312
```

### Deferred Install (preflight first, heavy install later)
```yaml
- name: Set up Python & uv (preflight)
  uses: hddio5421/ci-setup@v1
  with:
    python-version: '3.11'
    packages: requests
    cache-dependency-glob: requirements.txt

- name: Install Dependencies
  if: steps.guard.outputs.should_run == 'true'
  run: uv pip install --system --python "$(which python)" -r requirements.txt
```

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `python-version` | `'3.11'` | Python version for `actions/setup-python@v6` |
| `requirements` | `''` | Space-separated path(s) to requirements file(s) |
| `packages` | `''` | Additional package specs (quotes supported via `shlex.split`) |
| `fonts` | `'false'` | Set `'true'` to install Noto Sans TC via `hddio5421/cjk-fonts@v1` |
| `refresh-font-cache` | `'false'` | Forwarded to `cjk-fonts` `refresh-cache` input |
| `cache` | `'true'` | Forwarded to `setup-uv` `enable-cache` |
| `cache-dependency-glob` | `''` | Glob for `uv` cache key; defaults to `requirements` if set |
| `cache-suffix` | `''` | Cache suffix; defaults to `py<python-version>` |

## License

MIT License (see [LICENSE](LICENSE)).
