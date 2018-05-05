**Note: interface is draft right now!** 

It's not quite ready for humans.

pyctdev overview: https://github.com/pyviz/pyctdev


## Getting pyctdev

```
$ conda install -c pyviz/label/dev pyctdev
```

## Inspecting the tasks in a project

```
$ doit list
build_docs             build docs
develop_install        python develop install, with specified optional groups of dependencies (installed by conda only).
ecosystem_setup        Common conda setup (must be run in base env).
env_capture            Report all information required to recreate current conda environment
env_create             Create named environment if it doesn't already exist
env_export             Generate a pinned environment.yaml from specified env, filtering
list_envs
miniconda_download     Download Miniconda3-latest
miniconda_install      Install Miniconda3-latest to location if not already present
package_build          Build and then test conda.recipe/ (or specified alternative).
package_upload         Upload package built from conda.recipe/ (or specified alternative).
pip_on_conda           Experimental: provide pip build env via conda
test_all_recommended   Run all recommended tests
test_examples          Test that default examples run
test_examples_extra    Test that all examples run
test_flakes            Flake check python and notebooks
test_unit              Run unit tests with coverage
```



```
$ doit info develop_install

develop_install

python develop install, with specified optional groups of dependencies (installed by conda only).

status     : run
 * The task has no dependencies.

params     :
 - {'name': 'options', 'long': 'options', 'short': 'o', 'type': <class 'list'>, 'default': ['tests']}
 - {'name': 'channel', 'long': 'channel', 'short': 'c', 'type': <class 'list'>, 'default': []}
```


## Setting up a development environment 

(if you don't already have one)

```
$ doit env_create -c pyviz/label/dev --name=envname
$ conda activate envname
```

This just runs `conda create -c ... -n ...` (or python equivalent if you are in pip ecosystem), and additionally installs pyctdev into the environment (`conda install -c ... -n ... pyctdev`).


## Installing package into development environment

```
$ doit develop_install -c pyviz/label/dev
```

That will install the required and test dependencies using conda (or pip if you have selected pip backend), getting them from pyviz/label/dev (and defaults).

You can install more dependencies with `-o`. E.g. `doit develop_install -c pyviz/label/dev -o recommended` or `doit develop_install -c pyviz/label/dev -o doc`. See the project's setup.py for available groups. `-o` (like `-c`) can be passed multiple times.

## Testing

All test commands are defined in tox.ini, and just call standard external tools (e.g. pytest).

### unit tests

Our projects all have unit tests, though may run them with different tools.

```
$ doit test_unit
```

A project may define other test environments e.g. extra dependencies that may affect behavior. In that case, pass `--test-what` (TODO: rename!) and the name e.g. `with_xarray`. This will not alter your environment, so you should have already set it up to support these tests (e.g. maybe re-runnning `develop_install` with an extra set of dependencies (`-o`).

(At package building time, the same can be specified for tests there. So you don't have to test all things in your development environment, which would require installing and uninstalling various dependencies.)

### flake tests

```
$ doit test_flakes
```

This will flake check python code and notebooks. Should only ever tell you about undefined names and unused imports (i.e. only things that there's no good reason to ever have, or make anyone else read...).

### Run examples

Currently just a subset of notebooks

```
$ doit test_examples
```

Or all if you have things set up right (data, dependencies - maybe with `package fetch-data --path examples/` and `doit develop_install -o examples`): 

```
$ doit test_examples_extra
```

### Run all tests

```
$ doit test_all
# or doit test_all_recommended
```


## Build docs

TODO

## Build and test package

Over a matrix (config format yet to be chosen, command line options for now) of python36, python27, all tests, default environment, environment with xarray: 

```
$ doit package_build -c pyviz/label/dev --test-group=all --test-python=py27 --test-python=py36 --test-what=default --test-what=with_xarray
```

## Generate an environment file

Containing only direct dependencies:

```
$ doit env_export (not ready for humans)
```

## Generate tightly pinned environment file or package

```
$ doit env_export --pin-deps-as-env env-name (uses deps from env-name, env-name will be created now if doesn't exist, not ready for humans)
```

```
$ doit package_build --pin-deps-as-env env-name (uses deps from env-name, env-name will be created now if doesn't exist, not ready for humans)
```