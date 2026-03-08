# pyenv-outdated

A [pyenv](https://github.com/pyenv/pyenv) plugin that checks if your installed Python versions are up to date, like `brew outdated` for Homebrew.

## Commands

### `pyenv outdated`

Shows installed Python versions that are behind the latest available patch release.

```
$ pyenv outdated
3.10.19 -> 3.10.20
3.11.14 -> 3.11.15
```

### `pyenv upgrade`

Installs the latest patch release for each outdated version.

```
$ pyenv upgrade
The following upgrades are available:
  3.10.19 -> 3.10.20
  3.11.14 -> 3.11.15

Proceed with upgrades? [y/N] y

Installing 3.10.20...
[...]
Installing 3.11.15...
[...]
Done. You may want to uninstall old versions with:
  pyenv uninstall 3.10.19
  pyenv uninstall 3.11.14
```

## Installation

### With Git

```sh
git clone https://github.com/jeffreybreen/pyenv-outdated.git $(pyenv root)/plugins/pyenv-outdated
```

### With Homebrew

Coming soon.

## How It Works

Both commands compare your installed CPython versions (from `pyenv versions --bare`) against the latest available versions (from `pyenv install --list`), grouped by minor release series (3.10, 3.11, etc.). Only standard CPython releases are considered — dev, alpha, beta, rc, and free-threaded builds are excluded.

## Future Enhancements

- Support for non-CPython flavors (PyPy, Anaconda, etc.) — currently omitted because each flavor uses a different versioning scheme

## License

MIT
