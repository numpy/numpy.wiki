(Please update or delete the page when it becomes outdated.)

It is possible to test numpy reference counts using [`pytest-leaks`](https://pypi.org/project/pytest-leaks/) which as of now (July 2019) runs mostly clean through with NumPy.

To do this you need to:
 1. Have a python debug build available (I use the `python3-dbg` as provided by debian)
 2. Install `pytest-leaks`:
    * `pip install pytest-leaks`, note that you need version 3 for newer python version support.
 3. Make sure you have an up to date Cython (as of July 2019 the dev version), since that fixes cython related leaks seen in numpy (which may mean the development version).
 4. Run `git clean -xdf` in the numpy directory (make sure not to delete any new work related files)
 5. **Apply https://github.com/numpy/numpy/pull/13871** or any test involving object arrays (and sometimes it is hard to see temporary ones) will cause false positives! (should be merged soon, in which case a development version will be fine).

You can now run: `python3-dbg  runtests.py -v -- -R 2:3`  (runs each test 2 times for "warm up" and then checks that the reference count does not change for another 3 runs), or similar incarnations.

The numpy tests in master run cleanly (with the exception of f2py, distutils, 2 tests that must fail and one or two corner cases), so using a debug install of NumPy, the same process can be used for example to test SciPy, with hopefully no, or few false positives due to errors inside of NumPy. (Some tests fail, becaues they cannot be run multiple times correctly)