TODO: turn into checklist

TODO: combine with the various similar procedures we've had around the place

TODO: flesh out the steps

Push dev tags (`vX.Y.ZaN`) to get packages on pyviz/label/dev until there's a satisfactory package.

Packages are tested automatically, but only by unit tests and running a limited set of the notebooks. Additionally, the uploaded packages are not yet tested on other platforms (even if the regular tests are run on other platforms; https://github.com/pyviz/pyct/issues/7).

Therefore, to determine if a package is satisfactory, some manual testing is required. Get the package, copy the examples, and download the data:

```
$ cd /scratch

# conda
$ conda create -n releasetest python=2.7
$ conda activate releasetest
$ conda install -c pyviz/label/dev datashader
$ datashader examples

# or pip
$ python -m venv ./releasetest
$ source ./releasetest/bin/activate
$ pip install --pre --upgrade --index-url=https://test.pypi.org/simple --extra-index-url=https://pypi.org/simple datashader
$ datashader examples


$ datashader --version # matches what you expect?
$ cd datashader-examples
```

Things to try:

  * conda/pip `install jupyter notebook` and try out the notebooks

  * try out the apps

  * Run *all* the notebooks (not just the limited set run during automated testing). Install `pytest flake8 nbsmoke` to get the test dependencies, then `pytest --nbsmoke-run -k ".ipynb" --ignore-nbsmoke-skip-run`

  * Open and inspect the packages from https://test.pypi.org/project/datashader/ and https://anaconda.org/pyviz/datashader





## What can go wrong between dev tag and release tag?

The dev packages are built and tested using pyviz/label/dev. That means they get other pyviz/label/dev packages. The release packages are built and tested using pyviz. That means they get other pyviz packages (not dev). So you can imagine a dev package being fine, but a release package failing, because of dependendencies.
