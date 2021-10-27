# The Basics
The syntax is: `mintpr filetype dynamicrange inlocation instances interpolatedrate encoder outlocation`

`mintpr` is to initialize the program, `filetype` is the file format that the input videos are in, `dynamicrange` is the dynamic range of the input videos, `inlocation` is the location of the input video file(it MUST be absolute and must direct to the folder that the video/videos is/are in), `instances` is how many concurrent threads you want, `interpolatedrate` is what you want the output frame rate to be, `encoder` is what encoder you want, and `outlocation` is pretty much the same as the inlocation except it is for the ouput file.

### Examples
So for instance, if you wanted to interpolate an sdr, mp4 file to 60fps encoded with h264 using 2 threads, then you would type: 
```
mintpr mp4 sdr "location" 2 60 h264 "location"
```
If you wanted to interpolate an hdr, mkv file to 100fps encoding with hevc using 1 thread, then you would type:
```
mintpr mkv hdr "location" 1 100 hevc "location"
```

# The Details
## MintPR
`MintPR` is the string you have to give to initialize the program, the way it works whenever you initialize it is by being in the externals folder which is where the file interpolation.bat is located.
## Filetype
`filetype` is known in the code as fileType, it is the container format that the input videos are in, this is important so that we can know what files are the input files and also being able to read a lot of the attributes that the videos contain, like resolution and duration.
## Dynamicrange
`dynamicrange` is known in the code as dynamicRange, this is as you would have guessed, the dynamic range of the input video, this is important to figure out an appropriate bitrate and maxbitrate for the output file, I would highly recommend that if you are making HDR content, that you interpolate the video first before you start work on colour correction, however since I do not have raw video readily available to me, I cannot test if raw files even work, if they don't, please feel free to colour correct the video first, export it, and then interpolate it through the program.
## Inlocation
`inlocation` is known in the code as inLocation, it MUST be absolute and must direct to the folder that the video/videos is/are in, the reason for is that the interpolation program does not run in the directory that you are in, it always runs in the externals directory, it can be a relative path if the file is in the externals folder, however, all other cases must be absolute, it also should lead to the folder that the video/videos is/are in because the algorithm can be quite quick and so being able to set the program multiple videos makes sure that there is no down time between each video.
## Instances
`instances` is how many concurrent threads you want, I would highly recommend that you do not put values higher than the amount of threads that you have, as this does not increase performance but rather starts decreasing performance, the reason for this is because your cpu starts needing to spend valuable processing time to calculate what instance should be run at any given time.
## Interpolatedrate
`interpolatedrate` is known in the code as interpolatedRate, I would recommend that you do not set values higher than 2x the frame rate of your input video, the reason is anything above 2x the input frame rate gives not so great results, however it isn't totally not allowed, you can certainly do that if you want, just make sure that your output frame rate is a multiple of your input frame rate, this is because this makes sure that you aren't creating entirely new frames that had to be 100% recreated and will give you the best results.
## Encoder
`encoder` is quite simply what encoder you want to use, there used to be all the different hardware accelerated encoders, however because the bulk of the work is done in the interpolation step and not in the encoding step, I have simplified it down to h264 and hevc, if you do not know what either of those mean, just choose h264, especially if you are uploading the output video to any social media platform.
## Outlocation
`outlocation` is know in the code as outLocation, as the top description says, it's basically the same as the inlocation, it has to be an absolute path and it has to lead to the folder that the output video will go to.

# Conclusion
And that's it! Hopefully this explained well enough all of the different settings, what they do, what they mean, what options there are, and if you have any questions, feel free to create a discussion in the discussions tab.