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

### Development within PyCharm

If you're developing in PyCharm, you will need to Edit Run/Debug Configurations (usually in a pop-up
menu item at the top right of the PyCharm main window). Add an item to the Python section and make sure
is showing Script Path at the top left of the content portion of the panel. If it is showing Module Name,
change it to Script Path.

Next you will need to save the following code to a new file `launch.py` (you can put this anywhere). This
short program allows PyCharm to launch Nion Swift as Python, but run Swift.exe.

```
import subprocess
import sys
proc = subprocess.Popen(sys.argv[1:], universal_newlines=True)
proc.communicate()
```

Now, back in PyCharm Edit Run/Debug Configuration, you will change the Script Path to the path of `launch.py`.

In the Parameters line, you will pass three parameters, separated by spaces:

`"/path/to/Swift.exe" "/path/to/miniconda/env/dev" nionui_app.nionswift`

Finally, make sure the Python interpreter is set to something that can run `launch.py` (usually the same
as you pass to Nion Swift).

How does this work? PyCharm launches `launch.py` as a Python program with the parameters you specify in the Parameters line. These parameters tell `launch.py` to run `Swift.exe` with two parameters to it: the Python interpreter to use and the application to load (`nionui_app.nionswift`).

This technique allows Nion Swift to launch from PyCharm. The drawback is that since Swift is launched as a secondary process (via `launch.py`), no debugging is available.

We're investigating other techniques to launch Nion Swift with debugging enabled.

## Installing Additional Packages

If you are developing a camera or another Nion Swift package, you can follow the methods above.

    $ git clone https://github.com/nion-software/nionswift-instrumentation-kit.git
    $ pip install -e nionswift-instrumentation-kit

A microscope simulator:

    $ git clone https://github.com/nion-software/nionswift-usim.git
    $ pip install -e nionswift-usim

### Other Notes (2018-11-30)

- Install NotePad++
- Install Git
- Install conda (`C:\NionApps\Miniconda3`)
```
C:\NionApps\Miniconda3\Scripts\Activate.bat
conda create -n developer scipy pytz h5py pillow tzlocal -y
conda activate developer
```
```
cd C:\NionApps
mkdir Developer\trunk
cd Developer\trunk
```
```
git clone https://github.com/nion-software/nionutils.git
git clone https://github.com/nion-software/niondata.git
git clone https://github.com/nion-software/nionui.git
git clone https://github.com/nion-software/nionswift.git
git clone https://github.com/nion-software/nionswift-io.git
git clone https://github.com/nion-software/nionswift-instrumentation-kit.git
git clone https://github.com/nion-software/nionswift-video-capture.git
git clone https://github.com/nion-software/eels-analysis.git nionswift-eels-analysis
git clone https://github.com/nion-software/experimental.git nionswift-experimental
```
```
pushd nionutils
python setup.py develop
popd
pushd niondata
python setup.py develop
popd
pushd nionui
python setup.py develop
popd
pushd nionswift
python setup.py develop
popd
pushd nionswift-io
python setup.py develop
popd
pushd nionswift-instrumentation-kit
python setup.py develop
popd
pushd nionswift-video-capture
python setup.py develop
popd
pushd nionswift-eels-analysis
python setup.py develop
popd
pushd nionswift-experimental
python setup.py develop
popd
```
```
conda install -c nion nionswift-tool
```
- Copy the DLL files to Python environment
```
git clone https://github.com/nion-software/nion-instrumentation.git
pushd nion-instrumentation
python setup.py develop
popd
```
- install PyCharm CE, run with defaults
- configure interpreter to point to conda developer environment
- configure the project to point to Developer\trunk
- add configuration (Python)
- Windows script: `C:\NionApps\Miniconda3\envs\developer\Scripts\nionswift-script.py`
- macOS script: `/path/to/miniconda3/envs/test/bin/nionswift-tool`
