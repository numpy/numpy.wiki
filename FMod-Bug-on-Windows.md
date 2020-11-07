There is a Bug with `fmod` on windows, see <https://tinyurl.com/y3dm3h86>

To prevent unexpected runtime behavior, opencv contains a Check for this:

    try:
        a = arange(13 * 13, dtype= float64).reshape(13, 13)
        a = a % 17  # calls fmod
        linalg.eig(a)
    except Exception:
        raise RuntimeError("The current Numpy installation (...) fails to pass a sanity check due to a bug in the windows runtime. ...

See Pull Request https://github.com/numpy/numpy/pull/17553

# Workaround

you either deactivate the call to `_win_os_check` in `numpy/__init__.py` and live with buggy math, or switch to a 32 bit python installation.