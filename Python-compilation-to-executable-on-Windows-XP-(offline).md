# Python compilation to executable on Windows XP (offline)

A python script, along with its runtime dependencies, can be compiled into a portable executable using [PyInstaller](https://pyinstaller.org).

It may be either a folder containing the executable binary and other files, or a standalone executable which unpacks said files into a temporary folder before running (slower startup depending on executable size, but more portable as a result). The latter is enabled by option `--onefile`.

Additionally, on Windows there's a distinction between console and windowed applications; the latter can be enabled by passing `-w`/`--windowed`, but starting from v3.5, this is enaled by extension `.pyw` instead. (Note: the latest version supporting WinXP is v3.2.1)

A basic usage example can be found in [the TaskConv compile script](https://github.com/LeXofLeviafan/TaskConv/blob/master/TaskConv/scripts/compile.sh#L4); it places the generated `.spec` file inside the `build/` artifacts folder (so that it's removed after compilation), enables `--onefile` mode, sets output directory to `.`, and indicates the main Python module file.

## Setup instructions

This had been tested for two Python versions: **3.3.2** (the one installed on DL servers), and **3.4.4** (the newest supported by WinXP).

### Setup Windows SDK

* Uninstall **Microsoft Visual C++ 2010 Redistributable** if present (all versions and architectures).  
  If present, it can cause an error on Windows SDK 7.1 installation.
* Install **Microsoft .NET Framework 4** if not present. ([`dotNetFx40_Full_x86_x64.exe`][.NET Framework 4])
* Install **Microsoft Windows SDK for Windows 7 and .NET Framework 4**. ([`GRMSDK_EN_DVD.iso`][Windows SDK])  
  Check only the following options:
  - _Windows headers and libraries_
  - _Visual C++ Compilers_
  - _Windows Native Code Development\Tools_
* Install **Microsoft Visual C++ 2010 Service Pack 1 Compiler Update for the Windows SDK 7.1**. ([`VC-Compiler-KB2519277.exe`][MSVC 2010 SP1 compiler])  
  This updates the compiler to Visual C++ 10.0 SP1.
* Reinstall **Microsoft Visual C++ 2010 Redistributable** ([`vcredist_x86.exe`][MSVC 2010 SP1 redistributable]).
* The `setuptools` Python package version must be at least 24.0. ([`setuptools-39.2.0.zip`][setuptools])

### Fix `vcvarsall.bat` in Windows SDK installation

(_It's broken after installation, for whatever reason._)

* In system registry, set `HKLM\SOFTWARE\Microsoft\VisualStudio\SxS\VS7\10.0` to
  `C:\Program Files\Microsoft Visual Studio 10.0\` (it's missing)
* In `C:\Program Files\Microsoft Visual Studio 10.0\Common7\Tools\VCVarsQueryRegistry.bat`,
  replace `v7.0A` with `v7.1` in the line 26 (`:GetWindowsSdkDirHelper`)

### Install PyInstaller (globally or in a venv)

Install `pywin32==221` ([`pywin32-221.zip`][pywin32] – run `py setup3.py install`)  
Install [`pypiwin32==221`][pypiwin32 stub] (a stub would work, too)  
Install [`PyInstaller==3.2.1`][PyInstaller]

(You can build a WHL file for pypiwin32 with [wheel][wheel]; 0.37.1 is the newest version working on WinXP.)


[Windows SDK]: https://www.microsoft.com/en-us/download/details.aspx?id=8442
[.NET Framework 4]: https://www.microsoft.com/en-in/download/details.aspx?id=17718
[MSVC 2010 SP1 compiler]: https://www.microsoft.com/en-us/download/details.aspx?id=4422
[MSVC 2010 SP1 redistributable]: https://www.microsoft.com/en-us/download/details.aspx?id=26999
[setuptools]: https://pypi.org/project/setuptools/39.2.0/#files
[pywin32]: https://github.com/mhammond/pywin32/releases/tag/b221
[pypiwin32 stub]: https://github.com/stonebig/pypiwin32
[PyInstaller]: https://github.com/pyinstaller/pyinstaller/releases/tag/v3.2.1
[wheel]: https://pypi.org/project/wheel/0.37.1/#files
