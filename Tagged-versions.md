KGS aims to use [Semantic Versioning](https://semver.org/) which means that commits to the `master` branch are given a version number MAJOR.MINOR.PATCH which increment the ..

* MAJOR version when you make incompatible API changes,
* MINOR version when you add functionality in a backwards-compatible manner, and
* PATCH version when you make backwards-compatible bug fixes.

An overview of released branches can be found (and downloaded as zip) at https://github.com/ExcitedStates/KGS/releases. To check out a particular tag in a new directory on the command line, run e.g.
```bash
git clone https://github.com/ExcitedStates/KGS.git KGSv1.1.1
cd KGSv1.1.1
git checkout 1.1.1
```

To create a new tag (after committing work in the `develop` branch), do
```bash
git checkout master
git merge --no-ff develop
git tag -a 1.x.y
git push
git push --tags
```
(replace `x` and `y` with proper increments of the version).