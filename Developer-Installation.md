This guide assumes you are familiar with the Python path and Python environments. See [Python Primer](Python-primer) for more info.

There are a few installation techniques and file layouts to use when installing Nion Swift. This one assumes you will be installing for development.

## Installing Python

First you should install either [Miniconda](https://conda.io/miniconda.html) (smaller, bare bones) or [Anaconda](https://www.anaconda.com/download/) (larger, everything included) to your system. If you use Miniconda, install the packages `scipy`, `h5py`, `pytz`, and `pip`. If you are running on Windows, `C:\Miniconda3` is a suggested installation directory.

Next, decide whether to install to the root Python environment or a custom environment. If you will be running multiple versions of Nion Swift during development or if you want to keep the stable production version separate  from the development version, it may be helpful to install into either a custom environment or a separate environment.

If you are installing in a custom environment (using `conda create` for instance), be sure to install `pip` *at the time you create the environment*. Failing to do so will inherit `pip` from the `root` environment and will not fully isolate your installation.

Next, ensure that the [Visual C++ Redistributables for VS 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48145) is installed.

## How Nion Swift Launches

Some background on how Nion Swift launches will be helpful.

Nion Swift is organized as a set of Python packages. A special executable file loads Python on the fly and then runs the base application, contained within the Python package `nionswift`.

When the user downloads the stable production version of Nion Swift, they get all required packages and the special executable launcher. The launcher uses the first command line argument as the Python environment, loads Python, and then runs the file `bootstrap.py` which in turn runs the file `main.py`. `main.py` in turn sets up the Python environment so that the necessary packages that make up Nion Swift (`nionutils`, `nionui`, `niondata`, and `nionswift`) are in the Python path, and then it runs the application in `nionswift`.

In the development version, you want to bypass the `main.py` file. To do that, you will need to have copies of the packages (`nionutils`, `nionui`, `niondata`, and `nionswift`) from GitHub, and you will need to tell Python where to find them, since you're not using `main.py` and that's where it is done when the using the production stable version.

## Configuration for Development

Assuming you have `git` and `python` installed and accessible via the command line, the following commands will put everything into place.

    $ git clone https://github.com/nion-software/nionutils.git
    $ git clone https://github.com/nion-software/nionui.git
    $ git clone https://github.com/nion-software/niondata.git
    $ git clone https://github.com/nion-software/nionswift.git
    $ pip install -e nionutils
    $ pip install -e nionui
    $ pip install -e niondata
    $ pip install -e nionswift

Next, you must get a copy of the executable which will launch Python and run the Nion Swift application. This [executable is available](https://github.com/nion-software/nionui-launcher/releases) on GitHub.

Finally, you must launch `NionUILauncher` (downloaded above) with *two* command line arguments: the Python environment and the application package.

    $ NionUILauncher.exe C:\Miniconda3 nionui_app.nionswift

Now you should have a working copy of Nion Swift.

## Installing Additional Packages

If you are developing a camera or another Nion Swift package, you can follow the methods above.

    $ git clone https://github.com/nion-software/nionswift-instrumentation-kit.git
    $ pip install -e nionswift-instrumentation-kit

A microscope simulator:

    $ git clone https://github.com/nion-software/nionswift-usim.git
    $ pip install -e nionswift-usim
