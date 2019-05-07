# Prerequisites

## Environment

* Windows 10 Pro April 2018 Update (1803)
* [WSL](https://en.wikipedia.org/wiki/Windows_Subsystem_for_Linux)/Ubuntu 18.04.2 LTS (bionic)
* [Anaconda](https://www.anaconda.com/distribution/)-4.6.14-py37_0
* [ADB](https://developer.android.com/studio/command-line/adb)-1.0.40 (SDK v28.0.2-5303910)

### Updating Anaconda, pip _et al._

    conda update -n root conda
    conda update --all
    python -m pip install --upgrade pip wheel setuptools

[[↬1](https://stackoverflow.com/a/45197778)]

## Installing Kivy and Buildozer

    python -m pip install docutils pygments pypiwin32 kivy.deps.sdl2 kivy.deps.glew
    python -m pip install kivy

…

[[↬1](https://kivy.org/doc/stable/installation/installation-windows.html)] [[↬2](https://github.com/klondikemarlen/Dimension/wiki/Installing-Kivy-on-Windows-10)]