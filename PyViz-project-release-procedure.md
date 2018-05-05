TODO: turn into checklist

TODO: combine with the various similar procedures we've had around the place

TODO: flesh out the steps

TODO: completely draft

# pyviz

Push dev tags (`vX.Y.ZaN`) to get packages on pyviz/label/dev until there's a satisfactory package. Or, if project is not on travis/you don't want to wait, you can build and test the package build locally, e.g. 

```
$ doit package_build -c pyviz/label/dev --test-python=py36 --test-group=unit
```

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

The dev packages are built and tested using pyviz/label/dev. That means they get other pyviz/label/dev packages. The release packages are built and tested using pyviz. That means they get other pyviz packages (not dev). So you can imagine a dev package being fine, but a release package failing, because of dependencies.

Again, you can try locally if you prefer, e.g.

```
$ doit package_build --recipe=core -c pyviz --test-python=py27 --test-group=unit && doit package_build --recipe=recommended -c pyviz --test-python=py36 --test-group=examples
```

# conda-forge

Once a release tag has been pushed, mature projects probably won't have to do anything for conda-forge. A PR will be opened automatically by conda-forge, and the package will be built, tested (but see https://github.com/pyviz/pyct/issues/25). Someone merge the PR to make it available.

Fast changing projects or those with tricky/many dependencies will likely need to update the c-f recipe. To do this, take the recipe from the pyviz package (not the templated version in the repository, but the rendered recipe in the package), and use it as reference for updating dependencies/pins etc.

# defaults

Once on c-f, ? file issue for defaults to update their fork of c-f ?
