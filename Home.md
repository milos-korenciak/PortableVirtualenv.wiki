Welcome to the PortableVirtualenv wiki!

This is distilled from [(mini)conda](https://conda.io) installation for:
* Mac amd64
* Lin amd64
* Win amd64
* Win i386
* (Mac arm64 is pending)

Just uncompress and activate like any virtualenv.

## Mac, Linux (Unix-es):

`$ . ./path/to/uncompressed/virtualenv/bin/activate`

OR better in 3.10 version (for general tools / program access on PATH):

`$ . ./path/to/uncompressed/virtualenv/bin/activate-nonisolated`

OR in 3.10 version (only tools in virtual env):

`$ . ./path/to/uncompressed/virtualenv/bin/activate-nonisolated`

## Win:

`> call .\path\to\uncompressed\virtualenv\Scripts\activate.bat`

OR better in 3.10 version (for general tools / program access on PATH):

`> call .\path\to\uncompressed\virtualenv\Scripts\activate-nonisolated.bat`

OR in 3.10 version (only tools in virtual env):

`> call .\path\to\uncompressed\virtualenv\Scripts\activate-isolated.bat`

## Work in it

Once you have activated it, you can start doing magic.

E.g. you can run python:

`python`

Or install any package for Python from pypi.org:

`python -m pip install django`

**OR - and this starts to become interesting - install ANYTHING from conda repos. E.g. even go lang, nodejs, or nice GUI app like Firefox (yes, full-featured GUI application!):**

`python -m conda install -c conda-forge go`

`python -m conda install -c conda-forge nodejs`

`python -m conda install -c conda-forge firefox`

## Updates of python & conda in the virtual env (3.10+)

For updating python in the activated virtualenv run:

`update_python`

For updating conda in the activated virtualenv run:

`update_conda`

Note: If you override internal packages by often run of _python -m pip install ..._ , you may render the virtual environment non-updatable. Usage of _pip install -m conda install ..._ solely should be much safer. (Usually of your python packages from pypi.org should be there also. Maybe check another channel: [conda-forge](https://anaconda.org/conda-forge/repo) = use _python -m conda -c conda-forge ..._ )