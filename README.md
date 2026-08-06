# Python Project Template

Install Copier:

```bash
uv tool install copier
```

Generate a new project:

```bash
copier copy --vcs-ref=HEAD /.../python-project-template /path/to/new-project
```

From the generated project directory, install dependencies:

```bash
uv sync --all-groups
```

Install pre-commit hooks:

```bash
uv run pre-commit install
uv run pre-commit install --hook-type commit-msg
```

Run validation:

```bash
uv lock
uv run ruff format .
uv run ruff check .
uv run ty check
uv run pre-commit run --all-files
```

Generated projects receive their own `README.md` from `README.md.jinja`. The template repository keeps this `README.md` as usage documentation for the template itself.
