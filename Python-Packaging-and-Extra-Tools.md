This page covers the extra files and tools which are in the library repository.

These are not things you need to know or will be tested on but provide context on basics of creating a Python package and the kind of tools which are used to format and check for common mistakes in Python code.

## Python setup Library files.
To install a library nowadays is done with [`pyproject.toml`](https://github.com/AST-Course/nm_lib/blob/master/pyproject.toml). `setup.py` and `setup.cgs` are being deprecated. `pyproject.toml` is distributed in blocks, and one can find the following: 

[build-system block]
Typically, [`pyproject.toml`](https://github.com/AST-Course/nm_lib/blob/master/pyproject.toml) will use setuptools. 

[project]
Describes the name of the library, description, authors, and keywords; readme and license files; required Python, classifier, and dependencies.

On top of these two main blocks, other additional blocks are: 

    [project.urls] which ... 
    [project.optional-dependencies] which  
    [tool.setuptools_scm] which, for instance, writes the version control
    [tool.setuptools]
    [tool.setuptools.packages.find]
    [tool.codespell]
    [tool.towncrier]

## Automated testing and stardarization. 

Other files relate to running [pre-commit](https://pre-commit.com), [tox](https://tox.wiki/en/4.23.2/), or [nox](https://nox.thea.codes/en/stable/). These can run unit tests to ensure that the library follows certain standards and can run in different environments. 

[`_typos.toml`](https://github.com/AST-Course/nm_lib/blob/master/_typos.toml) is in the list of words that are not a typo. So, when running pre-commit will not change them. 

[`ruff.toml`](https://github.com/AST-Course/nm_lib/blob/master/ruff.toml) to run the command-line tool that automates testing and standardizes multiple Python environments.
(should I add more info on what is in there?)

pre-commit will impose the codestyle and also find some minor possible bugs. This can be run every time before committing to Git by doing: 

      pre-commit run . 

similarly, this can be done with 
      
      tox -e codestyle

## Workflows

Finally, but not least, we can have workflows that will allow running [pre-commit](https://pre-commit.com), [tox](https://tox.wiki/en/4.23.2/), or [nox](https://nox.thea.codes/en/stable/) for various environments while we commit or merge into git. 

The workflow in `Github` is under [.github/workflows/filename.yml](https://github.com/AST-Course/nm_lib/tree/master/.github/workflows), whereas for `Gitlab` is a single file in main .gitlab-ci.yml

The workflow also works in blocks and allows the deployment of tools, run tox to test various environments, or pytest for unit tests.

The workflow in nm_lib will deploy codestyle with tox. and then test evoriments as well as it is ready to run a unit test for [exercise 2](https://github.com/AST-Course/AST5110/blob/main/notebooks/ex_2b.ipynb). In this course, we will learn how to add unit tests in [exercise 2](https://github.com/AST-Course/AST5110/blob/main/notebooks/ex_2b.ipynb)

There are other workflow and pipeline tools separated from Gitlab and Github, such as [Jenkins](https://www.jenkins.io). 


