# Description
There are multiple files inside of multiprocessing for FFmpeg interpolation and for the contibutors out there, I have decided to make a wiki page explaining what each file does so that they can properly develop the progrm.

# Each file
## interpolation.bat
This is by far the simplest file, all this does is echo the copyright statement, and go into the externals folder to be primed and ready for the incoming command to externals.bat.
## externals/interpolation.bat
This file handles from step 1-4 from the How The Program Works page, these steps include checking the inputs, setting up the workspace, reading different attributes of the input files & writing the findings, and splitting up the videos, to learn more click [here](https://github.com/presidente-nixon/Multiprocessing-for-FFmpeg-Interpolation/wiki/How-The-Program-Works).
## externals/algorithm.bat
This file handles from step 5-7 from the How The Program Works page, these steps include interpolation, stitching the split videos back together, and cleaning up the workspace, to learn more click [here](https://github.com/presidente-nixon/Multiprocessing-for-FFmpeg-Interpolation/wiki/How-The-Program-Works).
## externals/ffmpeg.exe
This is the backbone of the entire project, this is FFmpeg, this plays roles in step 4 and is the heart and soul of steps 5 and 6 from the How The Program Works page, these include splitting up the videos, interpolation, and stitching the split videos back together. The role it plays in step 4 is actually taking apart the videos.
## externals/ffprobe.exe
This program is also part of FFmpeg, however this file only let's us read different attributes about the incoming videos, this plays roles in steps 3 and 4, these include reading different attributes of the input files & writing the findings, and splitting up the videos. The role it plays in step 3 is the reading of the attributes of the video files, however, in this step, it only reads one thing, resolution, this is important to find the apropriate bitrate and maxbitrate, the role it plays in step 4 is reading the input files duration to find how long each split video should be, it's important to have the split videos as close as possible to the same duration so that each instance always has the same amount of workload.
# Conclusion
Hopefully you now understand what each file does, and how to develop the program, just be away that the entire program is coded in batch and externals/ffmpeg.exe and externals/ffprobe.exe are already compiled and so if you want to make any changes to them, you will have to go to [FFmpeg's website](https://www.ffmpeg.org/) to download and edit the source code, or go to their [github page](https://github.com/FFmpeg/FFmpeg).