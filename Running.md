## Introduction

ORB-SLAM2 builds three executables to handle the TUM, KITTI and EuRoC datasets (`mono_tum`, `mono_kitti`, `mono_euroc`). Each programme has a slightly different way of being invoked.

## KITTI

The KITTI executable is using a command line of the form:

 `./Install/bin/mono_kitti_d KITTI00-02.yaml ${your_kitti_dataset_folder}/sequences/00 ${result_file_name}`


## EuRoC

## TUM

3. The standard settings files are installed in `./Install/etc/orbslam2/Monocular`. You do not need to specify the directory. Therefore, a example command for running KITTI00 (using a debug build) is:
   
   (replace `00` with your sequence number)
   
   (a text files such as `result.txt` for result_file_name is perferred as you can open the file later in the text editor directly.):

 `./Install/bin/mono_kitti_d KITTI00-02.yaml ${your_kitti_dataset_folder}/sequences/00 ${result_file_name}`
   
 The release build would be:
 
   `./Install/bin/mono_kitti KITTI00-02.yaml ${your_kitti_dataset_folder}/sequences/00 ${result_file_name}`
   
If you have set the `PATH` variable as specified above, you can change it to:

   `mono_kitti KITTI00-02.yaml ${your_kitti_dataset_folder}/sequences/00 ${result_file_name}`

On Linux it is highly recommend you should become familiar with `valgrind`. See https://www.valgrind.org/docs/manual/quick-start.html
