# Aestimare

Level: Everything

Read [CONTRIBUTING.md](CONTRIBUTING.md) before changing this repository.

Use `KofTwentyTwo/standards` on `main` at `~/.local/share/standards`. For a fresh copy, run `git clone --depth 1 --branch main git@git.kof22.com:KofTwentyTwo/standards.git ../kof-standards` in bash.
Read `CORE.md`, `practice/agents.md`, `code/README.md` and `practice/changes.md`. For the files you change, see `code/python.md`.

## Commands

```bash
python3 -m compileall -q aestimare.py collectors analyzers generators
```

## Map

`aestimare.py` coordinates collection, analysis and report generation in `collectors/`, `analyzers/` and `generators/`.

## Traps

Compilation needs no account access. Keep assessment reports private and use synthetic input for tests.

## Differences

The forge names `develop` as the default branch. Use it as the base for new work unless the project specifies a different target.
