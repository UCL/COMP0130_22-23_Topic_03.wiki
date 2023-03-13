## Introduction

This code is a refactoring of the [ORB-SLAM2](https://github.com/raulmur/ORB_SLAM2) repository to make it easier to maintain, install and run across a wide range of platforms for teaching purposes. It uses up-to-date cmake, up-to-date DBoW2 and g2o libraries, supports all static and all dynamic libraries (for debugging) and 2011 era C++ for sleep, threads, namespaces, etc.

It has been succesfully built on Ubunutu (18.04 and 20.04), Windows 10 (natively and WSL2), Windows 11 (natively and WSL2), Intel Mac and M1 Mac.

## User-visible changes from the original ORB-SLAM2

1.  All executables are installed in `./Install/bin` and the suffix "_d" is used to denote debug builds.

   For instance, if you want to run mono_kitti with the default Build.sh file setting, the executable is at `./Install/bin/mono_kitti`. If you build with debugging enabled, the executable is at `./Install/bin/mono_kitti_d`.

2. The standard ORB vocabulary is loaded by default and does not have to be specified on the command line. (It is installed in `./Install/var/lib/orbslam2` subdirectory). The system will try to load the binary version of the vocabulary. If it is not able to, it will load the text version, convert it, and save the binary version to the same directory. This speeds up start up times from several seconds to less than 0.5s.

3. The standard settings files are installed in `./Install/etc/orbslam2/Monocular`. You do not need to specify the directory - it is computed automatically depending upon the application type. See [[Running]] for details on how to invoke the programmes.

4. Some debugging is provided on command line arguments. The original programmes hung or crashed if the inputs were illegal.