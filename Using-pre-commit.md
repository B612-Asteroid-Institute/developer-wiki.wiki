## pre-commit 

[pre-commit](https://pre-commit.com/) is a system for running linters and code formatters.

pre-commit sets the versions of these code analysis tools, and serves as an entrypoint for running them.

## Standard hooks

Here is a standard pre-commit configuration:
```yaml
repos:
-   repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.4.0
    hooks:
    -   id: trailing-whitespace
        args: [--markdown-linebreak-ext=md]
    -   id: end-of-file-fixer
    -   id: check-yaml

- repo: https://github.com/PyCQA/flake8
  rev: 6.0.0
  hooks:
  - id: flake8

- repo: https://github.com/PyCQA/isort
  rev: 5.11.4
  hooks:
  - id: isort
    additional_dependencies:
      - toml

- repo: https://github.com/psf/black
  rev: 22.12.0
  hooks:
  - id: black
```

Some projects may additionally use the mypy hook for Python typechecking.

The hooks included here are:

 - **trailing-whitespace**: Deletes trailing whitespace from files.
 - **isort**: Sorts import statements at the start of Python modules.
 - **black**: Formats Python code consistently.
 - **flake8**: Lints Python code.
 - **check-yaml**: Checks for YAML syntax errors and common mistakes.
 - **end-of-file-fixer**: Standardizes the last character in files.

### pre-commit installation

pre-commit should be installed automatically inside development Docker containers.

If you're developing on your local machine without Docker, for example using virtualenvs, install it using 
```
pip install pre-commit
``` 

Or, if you're a conda user,

```
conda install -c conda-forge pre-commit
```

### Repo setup
Once pre-commit is installed, you can install the hook for a particular repository with `pre-commit install-hooks`, run from the root of the repository. 
This will install all the linters and tools in an isolated environment, just for that repository.

### Running pre-commit
There are two ways you may choose to run pre-commit. You can run it
manually, or you can run it automatically before every commit.

Running it automatically ensures that you don't forget to do it, but it can slow you down, and running it automatically inside Docker isn't described in this document. It's probably possible, we just don't have a way written down.

pre-commit generally only checks files that you have changed. It does this by comparing against git. This means that `pre-commit` will
**only** check files you have staged (ones you have `git add`-ed). It will check the staged versions of those files.

#### Running pre-commit manually

Run `pre-commit run` to run linters against any files that you have changed.

Run `pre-commit run --all-files` to run linters against all files in the entire repository.

If you use a docker container for all development, you can use `docker-compose run precovery pre-commit run [--all-files]` to run within the container.

#### Running pre-commit automatically before every commit

Run `pre-commit install` to set up git hooks. These will block any commits if your changes don't pass the lint tests.

Sometimes, you might not pass lint but need to commit anyway. If you have automatic pre-commit enabled, this can get in the way.

You can disable all checks by using `git commit --no-verify`. You can disable a single check by using a `SKIP` environment variable. For example, to disable the `mypy` checks, use `SKIP=mypy git commit`.

You can skip multiple linters by passing a comma-separated list. For example, `SKIP=mypy,black,flake8 git commit`.

The values you pass to SKIP are the pre-commit hook IDs. These can be found in `.pre-commit-config.yaml` in a repository.