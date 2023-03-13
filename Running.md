THIS NEEDS FINISHING AND THE DETAILS NEED TO BE CONFIRMED

## Introduction

ORB-SLAM2 builds three executables to handle the TUM, KITTI and EuRoC datasets (`mono_tum`, `mono_kitti`, `mono_euroc`). Each programme has a slightly different way of being invoked.

## KITTI

The KITTI executable is using a command line of the form:

 `./Install/bin/mono_kitti KITTI00-02.yaml ${your_kitti_dataset_folder}/sequences/00 ${result_file_name}`


## EuRoC

 `./Install/bin/mono_euroc TUM${tum_data}.yaml ${your_tum_dataset_folder} ${result_file_name}`

## TUM

 `./Install/bin/mono_tum TUM${tum_data}.yaml ${your_tum_dataset_folder} ${result_file_name}`
