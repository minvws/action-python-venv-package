# Python venv Package GitHub Action

This repository provides a reusable GitHub Action for creating a venv package for the specified Python version with the
installed requirements. When [Poetry](https://python-poetry.org/) or [uv](https://docs.astral.sh/uv/) is used, the
requirements will be exported and the requirements will be installed in the venv.

## Installation

### Requirements

- A Linux runner, for example `ubuntu-latest`. The action links `.venv/bin/python3` and `.venv/bin/python` to
  `/usr/bin/python3` and `/usr/bin/python`.
- The repository must be checked out, either with `actions/checkout` in a previous step or by setting
  `checkout_repository` to `"true"`.
- The working directory must contain a `requirements.txt`, `poetry.lock` or `uv.lock` file. When no
  `requirements.txt` is present, it is exported from `poetry.lock` or `uv.lock`.
- The workflow should run on a tag push: the tag name (from `GITHUB_REF`) is used as the version in the package name.

### Install

No installation is needed. Reference the action in a workflow step:

```yml
uses: minvws/action-python-venv-package@v1
```

## Configuration

The action has the following inputs:

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `python_version` | Yes | | Which version of Python to use. For example `"3.11"` or `">=3.9 <3.14"`. |
| `package_file_name` | Yes | | File name for the venv package. For example `nl-example-package`. |
| `checkout_repository` | No | `"false"` | Whether to checkout the repository in the action. Boolean string, for example `"true"`. |
| `split_git_requirements` | No | `"true"` | Whether to split git requirements dependencies. Boolean string, for example `"false"`. |
| `working_directory` | No | `"."` | Directory containing the Python project. The directory should contain a `requirements.txt`, `poetry.lock` or `uv.lock` file. |

When `split_git_requirements` is `"true"`, requirements installed from git (`git+`) and regular package requirements
are installed separately with `pip install --no-deps`.

## Usage

To use the action, add it to a workflow in your repository:

```yml
name: Build Python project

on:
  push:
    tags:
      - v*

jobs:
  venv-package:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v5

      - name: Build venv package
        uses: minvws/action-python-venv-package@v1
        with:
          python_version: <python_version>
          package_file_name: <package_file_name>
```

Replace `<python_version>` with the Python version your project needs and replace `<package_file_name>` with the
desired name for the package. See [Configuration](#configuration) for details.

In this basic example, the workflow is executed automatically on push of tags.

### Result

This action will create a `.tar.gz` file containing the `.venv` directory. The file will be available as an artifact.
The `.venv` directory also contains a `version.json` file with the release version and the git commit SHA.

The name of the artifact will be `<package_file_name>_venv_<tag_version>_python<python_version>.tar.gz`. For example
`nl-example-package_venv_v0.0.1_python3.9.tar.gz`.

The uploaded artifact will have a limited lifetime depending on what is currently configured.

## Contributing

If you encounter any issues or have suggestions for improvements, please open an issue or submit a pull
request on the [GitHub repository](https://github.com/minvws/action-python-venv-package). For non-trivial changes, we recommend
opening an issue first so we can discuss your planned changes. This increases the chance that your pull
request will be accepted.

If you want to contribute a new pipeline, please check the reusable workflow guidelines in the
[GitHub documentation](https://docs.github.com/en/actions/using-workflows/reusing-workflows#creating-a-reusable-workflow).

## License

This repository is released under the EUPL-1.2 license. See [LICENSE](./LICENSE) for details.

This repository follows the [REUSE Specification](https://reuse.software/spec-3.3/).
See [REUSE.toml](./REUSE.toml) for details.

## Part of iCore

This package is part of the iCore project.
