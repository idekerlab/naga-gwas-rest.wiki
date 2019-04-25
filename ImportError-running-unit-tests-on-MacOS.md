On MacOS with anaconda installed running `make test` may output this error message:

```Bash
    return _bootstrap._gcd_import(name[level:], package, level)
  File "/Users/$USER/miniconda3/lib/python3.6/site-packages/matplotlib/backends/backend_macosx.py", line 14, in <module>
    from matplotlib.backends import _macosx
ImportError: Python is not installed as a framework. The Mac OS X backend will not be able to function correctly if Python is not installed as a framework. See the Python documentation for more information on installing Python as a framework on Mac OS X. Please either reinstall Python as a framework, or try one of the other backends. If you are using (Ana)Conda please install python.app and replace the use of 'python' with 'pythonw'. See 'Working with Matplotlib on OSX' in the Matplotlib FAQ for more information.
```

To fix this run the following (not sure if it should be **TkAgg** or just **Agg** below):

```Bash
echo "backend : TkAgg" > ~/.matplotlib/matplotlibrc
```

Above is from [this page](https://stackoverflow.com/questions/29433824/unable-to-import-matplotlib-pyplot-as-plt-in-virtualenv), its a problem with matplotlib and anaconda]