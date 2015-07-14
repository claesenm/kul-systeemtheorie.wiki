This is a Python programming guide, for more details on making notebooks please visit [[ipython]].

Lets start at the very beginning, a very good place to start:
* [download Python](https://docs.python.org/downloads)
* Python installation: [official](https://wiki.python.org/moin/BeginnersGuide/Download), [Windows specific](http://docs.python-guide.org/en/latest/starting/install/win/)
* [official Python manual](https://docs.python.org/2/tutorial/)

Alternatively, a handy and very straightforward way to install Python is to use the Anaconda Python distribution. This Python distribution automatically comes with iPython, and already has a large number of popular libraries included (such as NumPy, matplotlib, SciPy):
* [download Anaconda](https://store.continuum.io/cshop/anaconda/)

Installing new Python libraries is easy, depending on your current configuration some or all of the following will work (may require sudo priviliges):

> pip install PACKAGE_NAME

or download the package, unzip it and then run

> python setup.py install

in the freshly unzipped folder.

You will need to install the following libraries for sure:
* [NumPy](http://www.numpy.org): for matrix computations
* [matplotlib](http://matplotlib.org/): for plotting, see more [here](https://github.com/claesenm/kul-systeemtheorie/wiki/Interactive-figures-in-Python)
* [SciPy](http://docs.scipy.org/doc/scipy/reference/signal.html): for the signal processing library

Additional neat packages are abundantly available, for example on the [Python Package Index (PyPI)](https://pypi.python.org/pypi). You can use whichever version of Python you want, but make sure your code is compatible with Python 2.7 (the easiest way to ensure this is to use that version).