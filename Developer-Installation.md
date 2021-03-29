This guide assumes you are familiar with the Python path and Python environments. See [Python Primer](Python-primer) for more info.

There are a few installation techniques and file layouts to use when installing Nion Swift. This one assumes you will be installing for development.

## Nion Swift Library Structure

The Nion Swift project is broken into several distinct libraries.

- [`nionswift`](https://github.com/nion-software/nionswift/) contains the Nion Swift application. It utilizes the libraries below.
- [`nionutils`](https://github.com/nion-software/nionutils/) contains utility functions that are used by other libraries, but not Nion Swift specific.
- [`niondata`](https://github.com/nion-software/niondata/) contains the data algorithms and works in conjunctions with NumPy and Scipy.
- [`nionui`](https://github.com/nion-software/nionui/) contains a general Pythonic user interface API that is used for Nion Swift, but not Nion Swift specific.
- [`nionswift-io`](https://github.com/nion-software/nionswift-io/) contains file handlers for importing/exporting data.
- [`nionswift-instrumentation-kit`](https://github.com/nion-software/nionswift-instrumentation-kit/) contains acquisition related user interface and algorithms.
- [`nionswift-tool`](https://github.com/nion-software/nionswift-tool) contains a Python launcher based on Qt/C++ with high performance display (threaded, low latency, high throughput).

## How Nion Swift is Launched

Nion Swift is a Python program running within an application launcher. There are a few different launchers available for different purposes.

- [`nionswift-tool`](https://github.com/nion-software/nionswift-tool) is the recommended launcher. It is a native C++ program that provides high performance display capabilities for everyday use.
- `PySide2` utilizes the official Qt Python bindings to launch Nion Swift. It is native C++ for the Qt part but does not provide high performance display capabilities. However, it is useful for launch Nion Swift with a Python debugger; and for prototyping Qt-based changes to eventually go into `nionswift-tool`. The [`PyQtProxy.py`](https://github.com/nion-software/nionui/blob/master/nion/ui/PyQtProxy.py) file implements the bulk of the underlying UI in Python when launching using this technique.
- `PyQt5` is an alternative set of Qt Python bindings to launch Nion Swift. It is similar in functionality to `PySide2` but from a 3rd party instead of the Qt Company.
- [`nionui-tool`](https://github.com/nion-software/nionui-tool) is the underlying C++ launcher on which `nionswift-tool` is based. It is nearly identical except for the executable name, icon, and default Python application. This would be the place for development of the launcher tool itself.

## Python Environments

First you should install either [Miniconda](https://conda.io/miniconda.html) (smaller, bare bones) or [Anaconda](https://www.anaconda.com/download/) (larger, everything included) to your system. If you are running on Windows, `C:\Miniconda3` is a suggested installation directory.

Next, decide whether to install to the root Python environment or a custom environment. If you will be running multiple versions of Nion Swift during development or if you want to keep the stable production version separate  from the development version, it may be helpful to install into either a custom environment or a separate environment.

If you are installing in a custom environment (using `conda create` for instance), be sure to install `pip` *at the time you create the environment*. Failing to do so will inherit `pip` from the `root` environment and will not fully isolate your installation.

Next, ensure that the [Visual C++ Redistributables for VS 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48145) is installed.

### Installation Notes

- Install NotePad++
- Install Git
- Install conda (`C:\NionApps\Miniconda3`)
```
C:\NionApps\Miniconda3\Scripts\Activate.bat
conda create -n developer python=3.8 scipy pytz h5py imageio pillow tzlocal -y
conda activate developer
```
```
cd C:\NionApps
mkdir Developer\main
cd Developer\main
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
python setup.py develop --no-deps
popd
pushd niondata
python setup.py develop --no-deps
popd
pushd nionui
python setup.py develop --no-deps
popd
pushd nionswift
python setup.py develop --no-deps
popd
pushd nionswift-io
python setup.py develop --no-deps
popd
pushd nionswift-instrumentation-kit
python setup.py develop --no-deps
popd
pushd nionswift-video-capture
python setup.py develop --no-deps
popd
pushd nionswift-eels-analysis
python setup.py develop --no-deps
popd
pushd nionswift-experimental
python setup.py develop --no-deps
popd
```
```
conda install -c nion nionswift-tool
```
- Copy the DLL files to Python environment
```
git clone https://github.com/nion-software/nion-instrumentation.git
pushd nion-instrumentation
python setup.py develop --no-deps
popd
```
- install PyCharm CE, run with defaults
- configure interpreter to point to conda developer environment
- configure the project to point to Developer\main
- add configuration (Python)
- Windows script: `C:\NionApps\Miniconda3\envs\developer\Scripts\nionswift-script.py`
- macOS script: `/path/to/miniconda3/envs/test/bin/nionswift-tool`
