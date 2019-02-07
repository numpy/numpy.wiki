This is a collection of ideas for changes that would break backwards compatibility and be inappropriate for anything but a major release.  If/when we do make a major release, we can then go through this list and see what can be taken along.

- Make the default integer type int64 at least on python 3, no matter what long is on the system (from @seberg).
- Removing ``NPY_CHAR`` (see https://github.com/numpy/numpy/issues/2801 and linked PRs/issues)
- Dtype cleanup ideas (see https://github.com/numpy/numpy/issues/2899)
- ~~Dropping Python 2.7 support (not technically backwards incompatible, but important enough to be on this list...)~~ (Already happening!)
- Make the `PyArray_Descr` and `PyUfunc_Object` structs opaque like we did with `PyArray_Object`, extracting `PyArray_Descr_Fields` etc - this allows us to make API changes more easily later.
- overhaul casting rules to avoid things like `uint64 + int64 -> float64`. Perhaps use "C-like" casting instead. See https://github.com/numpy/numpy/issues/12525.
- modify `NPY_SORTKIND` to allow different sorting algorithms (timsort, radixsort). THis requires a change in size of `PyArray_ArrFuncs` See https://github.com/numpy/numpy/pull/12586  https://github.com/numpy/numpy/pull/12586
- Increase NPY_MAXARGS to more than 32, see https://github.com/numpy/numpy/issues/4398.