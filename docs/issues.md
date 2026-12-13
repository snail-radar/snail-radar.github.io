---
sort: 7
---

# Tracking Issues

Please submit your issues to the [dataset_tools repository](https://github.com/snail-radar/dataset_tools/issues).

In the past, some issues were posted on the [source repository for this website](https://github.com/snail-radar/snail-radar.github.io/issues). Although these issues have been fixed and closed, they may serve as a useful reference.


# Known Issues

We have identified several issues in the dataset.

- [ ] To save storage space, the resolution of the ZED2i stereo images has been reduced to 640×360 in resolution since Dec 8 2023.

- [ ] In some sequences, the ZED2i images and IMU data have lower rates than the nominal values, likely due to low power voltage.

- [x] Residual time corrections:

The residual time corrections are given at [here](https://1drv.ms/x/c/60208caf9367dbb1/IQBuLcZshfLaR76nUoxUo_WzAaKdbyiL9ikUkrfhzHZBPWE) 
with an accompanying [readme](https://1drv.ms/t/c/60208caf9367dbb1/IQDD3WeduxYLTaM2RzhUBdjgAYKRjymwjStcjUDuItXdf5w).

**Just like time_corrections_set1 and set2.csv, these residual td have been applied to the sequence data**, including both topics in rosbags and files in data folders. Also, these residual time offset corrections have been accounted for in the reference trajectories, and the full trajectories, as we regenerate them from the time corrected lidar data.

- [x] The time offset estimates by swift_vio may not be reliable as it often produced divergent trajectories.

We updated the zed2i msg timestamps assuming that the zed2i stamped zed imu and camera msgs using the same clock, and uploaded again all seqs.

Also, we reran swift vio on all 44 seqs and got the time offsets for two seeds 0 ms and 60 ms.

The majority seqs lead to similar camera to imu time offsets for the two seeds; 
for those seqs of differing camera to imu time offsets between the two seeds, 
we recommend using a zero camera to imu time offset.

Details are given in [offset_review.README](https://1drv.ms/t/c/60208caf9367dbb1/IQBDgU-1LPqHQrV3JYIgYYtJAdOddGzGztDuzQMQQ2HFdOI) 
and [offset_review.csv](https://1drv.ms/x/c/60208caf9367dbb1/IQCGqT-A1IMiQohypOH0u8QNAXH0FLfeSR7xUKpMsVqiq-E).

Note the P column *reliable* in the csv file indicates whether the (zed) camera to (zed) imu time offsets are reliable.

# Lessons Learned in Creating the Dataset

- Double check every detail before setting out large-scale data collection.

- Moving objects and the SUV hood cause trouble for visual inertial odometry.

