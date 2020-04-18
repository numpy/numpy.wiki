If you are on this wiki page, you probably saw the error message:

```
IMPORTANT: PLEASE READ THIS FOR ADVICE ON HOW TO SOLVE THIS ISSUE!

Importing the numpy c-extensions failed. This error can happen for
different reasons, often due to issues with your setup.
```

The error has a few additional information to help you trouble shoot:
  * Your Python version
  * Your NumPy version

Please check both of these carefully to see if they are what you expect. You may need to check your `PATH` or `PYTHONPATH` environment variables (see "Check Environment Variables" below).

The following sections list commonly reported issues depending on your Setup. These will change with time as setups change. If you have an issue/solution that you think should appear on the list please edit the wiki page or open an issue so that we can add it. Please do not open an issue before carefully studying this page.

There are a few commonly reported issues depending on your system/setup. If none of the following tips help you, please be sure to note the following:
  * how you installed Python
  * how you installed NumPy
  * your operating system
  * whether or not you have multiple versions of Python installed
  * if you built from source, your compiler versions and ideally a build log

when investigating further and asking for support.

## Using Python from `conda` (Anaconda)

Please make sure that you have activated your conda environment. [See also the conda user-guide](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#activating-an-environment)


## Using Anaconda/conda Python within PyCharm

There are fairly common issues when using PyCharm together with Anaconda, please see the [PyCharm support](https://www.jetbrains.com/help/pycharm/conda-support-creating-conda-virtual-environment.html)

## Raspberry Pi

There are sometimes issues reported on Raspberry Pi setups when installing using `pip3 install` (or `pip` install). These will typically mention:
```
libf77blas.so.3: cannot open shared object file: No such file or directory
```

The solution will be to either:
```
sudo apt-get install libatlas-base-dev
```
to install the missing libraries expected by the self compiled NumPy (atlas is a possible provider of linear algebra).

*Alternatively* simply use the NumPy provided by raspian. In which case run:
```
pip3 uninstall numpy  # remove previously installed package
apt install python3-numpy
```

## All Setups

Occasionally there may be simple issues with old or bad installations of NumPy. In this case you may just try to uninstall and reinstall NumPy. Make sure that NumPy is not found after uninstalling.

## Development Setup

If you are using a development setup, make sure to run `git clean -xdf` to delete all files not under version control (be careful not to lose any modifications you made, e.g. `site.cfg`). In many cases files from old builds may lead to incorrect builds.

## Check Environment Variables

In general how to set and check your environment variables depends on your system. If you can open a correct python shell, you can also run the following:

```python
import os
PYTHONPATH = os.environ['PYTHONPATH'].split(os.pathsep)
print("The PYTHONPATH is:", PYTHONPATH)
PATH = os.environ['PATH'].split(os.pathsep)
print("The PATH is:", PATH)
```
This may mainly help you if you are not running the python and/or NumPy version you are expecting to run.