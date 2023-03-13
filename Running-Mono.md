## Introduction

ORB-SLAM2 builds three executables to handle the TUM, KITTI and EuRoC datasets (`mono_tum`, `mono_kitti`, `mono_euroc`). Each programme has a slightly different way of being invoked.

Instructions on how to run these datasets can be found on the [ORB-SLAM2 github page](https://github.com/raulmur/ORB_SLAM2) but we include details below.

## TUM Dataset

The data can be downloaded from [here](https://cvg.cit.tum.de/data/datasets/rgbd-dataset/download). Each dataset has a name of the form `fr_${fr_code}/${dataset_name}` on the webpage. When you download and uncompress it, you'll end up with a different folder name `${tum_dataset_folder}`. The command to run it is:

 `./Install/bin/mono_tum TUM${fr_code}.yaml ${your_tum_dataset_folder} ${result_file_name}`

## KITTI Dataset

KITTI is a widely-used dataset for SLAM in outdoor environments. It was collected at Karlsruhe. More details can be found on the [KITTI website](https://www.cvlibs.net/datasets/kitti/index.php).

The dataset can be obtained from [Visual Odometry / SLAM Evaluation 2012](https://www.cvlibs.net/datasets/kitti/eval_odometry.php). It consists of a series of about 22 sequences (or runs) which were taken in different parts of the city under slightly different conditions. The downloads consist of all the data for a particular type of sensor for all the runs. 

**For mono, only the _grey-scale_ dataset should be downloaded.**




KITTI sequences are numbered 0,...,21. For run `${kitti_sequence}`, ORB-SLAM is invoked using the command line of the form:

 `./Install/bin/mono_kitti KITTI${kitti_yaml_code}.yaml ${your_kitti_dataset_folder}/sequences/${kitti_sequence} ${result_file_name}`


In the 22 sequences, the first 11 (00-10) has ground truth for comparison. And ORB-SLAM embedded the lens calibration parameters for the first 13 sequences (00-12) in the yaml file it provided.
The `${kitti_yaml_code}` is determined as follows:

* For KITTI runs `00-02`: `00-02`
* For KITTI run `03`: `03`
* For KITTI runs `04-12`: `04-12`

## EuRoC Dataset

The [EuRoC dataset](https://projects.asl.ethz.ch/datasets/doku.php?id=kmavvisualinertialdatasets) is a challenging one which was collected for drone navigation. It consists of data collected from the drone (including camera and depth data) as well as very sophisticated ground-truth data from stand off outside-in tracking systems. There are two main sets of sequences: the machine hall (prefix MH) and the Vicon Room (prefix V).

All runs should be downloaded using the ASL format.

For a Vicon Room-related run  with sequence `${v_sequence}`, the command is:

 `./Install/bin/mono_euroc EuRoC.yaml ${your_euroc_folder}/cam0/data Examples/Monocular/EuRoC_TimeStamps/${mh_sequence}.txt`

For a machine hall-related run with sequence `${mh_sequence}`, the command is slightly different: `cam0` must be replaced by `mav0`. Therefore, the command is:

 `./Install/bin/mono_euroc EuRoC.yaml ${your_euroc_folder}/mav0/data Examples/Monocular/EuRoC_TimeStamps/${mh_sequence}.txt`
