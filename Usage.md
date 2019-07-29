Usage : - 

To use this project follow the steps mentioned below :  
1. Git clone the repository.
2. You can either directly install the dependencies from `requirements.txt` file or make a project level virtual environment and then install. The latter approach is recommended.
3. You can download the weights file from [here](https://drive.google.com/file/d/1pQhydDyJJqy95vdV8KCrKCM2XcDbM2xT/view?usp=sharing) and rename it to yolov3.weights
4. Create a new folder inside your repository and rename it to `sample_video`. This folder will contain the video clips on which you want to run the calibration program. Create another new folder and rename it to `polar`, they will store the start and endpoints of the line segments. For extrinsic as well as intrinsic calibration it is advisable to have videos from the cameras which captures an intersection where vehicles are moving in perpendicular directions.
5. Then run the calibration file with just the video name for instance: - `python3 calibration.py -video vlc-record-2019-05-17-10h41m37s-GP030106.MP4-.mp4 `
6. The video will start playing, showing the trajectories of vehicles. As soon as you see any of the vehicle crossing the frame in horizontal direction press the `ESC` key.
7. If you had set a display flag by adding `--display True` to the command, then you will see the few trajectories. Press `ESC` key once again.
8. This will output an intrinsic matrix and distortion coefficients on the terminal.
9. If you had set extrinsic flag also to True by `--extrinsics True`, the video will start playing again, but this time you will see bounding boxes on the vehicles, as well as multiple red lines, showing the motion of the vehicle.
10. After the video finishes, a file will be written in the polar, a number would be seen on the filename. That number would be the factor. This file and factor will be used for future extrinsic calibration.
11. Now run the post_calibration.py file with factor seen in the name of the file, video_file_name used for intrinsic calibration and the height of the camera from the ground for e.g. `python3 post_process_calibration.py --factor 229 --video vlc-record-2019-05-17-10h41m37s-GP030106.MP4-.mp4 --height 700`. In some time you will see two plots of votes in either direction for the estimation of the vanishing point. Close the plot one by one. Finally, you will see an orthographic image. This image can help you visualize the accuracy of the calibration.
11. As soon as you close the image, Extrinsic matrix will be displayed on the console.
