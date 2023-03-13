# Build instructions

The behaviour over all supported operating systems is designed to be very similar.

First check out the repository using the command:

`git clone https://github.com/UCL/COMP0130_22-23_Topic_03.git`

Change to the directory

`cd COMP0130_22-23_Topic_03`

You will need to install the dependencies, compile the third party libraries and compile the main executable. These steps have been automated as much as possible. You can build the code in `Debug` or `Release` mode. Three intermediate directories will be created: `Build/(BUILD_TYPE)` (which stores cmake intermediate build products), `Develop/(BUILD_TYPE)` (which contain the built intermediate libraries) and `Install` (which contains the final built executable).

## Linux (Native)

The code is supported on Ubuntu 20 and 22. Ubuntu 18 has not been checked for a while and might still be functional.

### Install prerequisites

Run:

`./Scripts/install_ubuntu_dependencies.sh`

This will install the missing dependencies.

### Build instructions

Run

`./Build.sh`

This will build the code in the `Source/ThirdParty subdirectory`, followed by the main ORB-SLAM2 code. If it is built successfully, you should see the program:

`./Install/bin/mono_tum`

You can build a debug version using:

`./Build.sh Debug`

In this case, the file will have the name:

`./Install/bin/mono_tum_d`

## Linux (WSL 2)

We've only tested Ubuntu 20.

### Install prerequisites

You first need to install and enable WSL2. The official Microsoft instructions for Windows 10 and 11 can be found on the page [Install Linux on Windows with WSL](https://learn.microsoft.com/en-us/windows/wsl/install).

The rest of the instructions are the same as native Linux.

Run:

`./Scripts/install_ubuntu_dependencies.sh`

This will install the missing dependencies.

### Build instructions

Run

`./Build.sh`

This will build the code in the `Source/ThirdParty subdirectory`, followed by the main ORB-SLAM2 code. If it is built successfully, you should see the program:

`./Install/bin/mono_tum`

You can build a debug version using:

`./Build.sh Debug`

In this case, the file will have the name:

`./Install/bin/mono_tum_d`

## Mac (Intel and Apple Silicon)

### Install prerequisites

You first need to install the xcode command line tools and homebrew. The instructions [here](https://www.freecodecamp.org/news/install-xcode-command-line-tools/) provide a simple overview how to do this.

Once installed, run:

`./Scripts/install_mac_dependencies.sh`

This will install the missing dependencies.

### Build instructions

Run

`./Build.sh`

This will build the code in the `Source/ThirdParty subdirectory`, followed by the main ORB-SLAM2 code. If it is built successfully, you should see the program:

`./Install/bin/mono_tum`

You can build a debug version using:

`./Build.sh Debug`

In this case, the file will have the name:

`./Install/bin/mono_tum_d`

## Windows (Native)

The Windows installation is a bit more awkward because Windows doesn't have a standard place to put build products, so we have to use a package manager. The manager we use is [vcpkg](https://vcpkg.io/en/index.html).

### Install prerequisites

You first need to install [git](https://git-scm.com/downloads) and [Visual Studio](https://visualstudio.microsoft.com/vs/community/).

Then follow the instructions from [getting started](https://vcpkg.io/en/getting-started.html) page to install vcpkg.

Once installed, run:

`.\Scripts\install_vcpkg_dependencies.bat`

### Build instructions

Set the environment variable `VCPKG_ROOT` to the location where you installed vcpkg. The file `%VCPKG_ROOT%\vcpkg.exe` should exist.

Run

`.\Build.bat`

This will build the code in the `Source/ThirdParty subdirectory`, followed by the main ORB-SLAM2 code. If it is built successfully, you should see the program:

`.\Install\bin\mono_tum.exe`

You can build a debug version using:

`.\Build.bat Debug`

In this case, the file will have the name:

`.\Install\bin\mono_tum_d.exe`

## Installing data

The datasets for ORB-SLAM2 can be found in the ORB-SLAM2 [github pages](https://github.com/raulmur/ORB_SLAM2) under section "4. Monocular Examples"


