THIS NEEDS FINISHING AND THE DETAILS NEED TO BE CONFIRMED

## Introduction

ORB-SLAM2 builds three executables to handle the TUM, KITTI and EuRoC datasets (`mono_tum`, `mono_kitti`, `mono_euroc`). Each programme has a slightly different way of being invoked.

Instructions on how to run these datasets can be found on the [ORB-SLAM2 github page](https://github.com/raulmur/ORB_SLAM2) but we include details below.

## TUM Dataset

The data can be downloaded from [here](https://cvg.cit.tum.de/data/datasets/rgbd-dataset/download). Each dataset has a name of the form `fr_${fr_code}/${dataset_name}` on the webpage. When you download and uncompress it, you'll end up with a different folder name `${tum_dataset_folder}`. The command to run it is:

 `./Install/bin/mono_tum TUM${fr_code}.yaml ${tum_dataset_folder} ${result_file_name}`

## KITTI

The KITTI executable is using a command line of the form:

 `./Install/bin/mono_kitti KITTI00-02.yaml ${your_kitti_dataset_folder}/sequences/00 ${result_file_name}`


## EuRoC

 `./Install/bin/mono_euroc TUM${tum_data}.yaml ${your_tum_dataset_folder} ${result_file_name}`

