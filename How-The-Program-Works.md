# The Steps
The best way to describe how the program works is in steps, step 1, check inputs, step 2, setting up the workspace, step 3, reading different attributes of the input files and writing the findings, step 4, splitting up the videos, step 5, interpolation, step 6, stitching the split videos back together, step 7, cleaning up the workspace. Also if you are using suspended sessions because you didn't complete the workload before hand, the steps would be, step 1, reading the settings, step 2, splicing each instances workload, step 3, interpolation, step 4, concating the split split videos, step 5, stitching the split videos back together, step 6, cleaning up the workspace.

## Each Individual Step
### Step 1 - Checking The Inputs
This step consists of mainly checking if you have selected a valid encoder, dynamic range, and, if you have standard version, how many instances you have, there are 2 valid encoders, there used to be 8, however, the other 6 encoders would not give enough performance gains that it did not matter at all to have them, the 2 valid encoders are h264 and hevc, if you have choosen something other than h264 and hevc, it will spit out an error, there are 2 valid dynamic ranges, they are sdr and hdr, if you choose something else, it will spit out an error and as for the instances, if you choose any number above 8, it will also spit out an error.

### Step 2 - Setting Up The Workspace
This step is all over interpolation.bat and so happens between other steps, what this step includes is creating the basic files needed like input, output, workspace, all the subworkspaces and sub-outs, and the algorithm.bats, it also includes copying the input file to the input folder so that it can be properly processed.

### Step 3 - Reading Different Attributes of The Input Files & Writing The Findings
This step reads the resolution of the input files, selects an appropriate bitrate and max-bitrate based on the resolution, interpolated rate, and dynamic range, and outputs that to a settings file.

### Step 4 - Splitting Up The Videos
In this step, the program splits the video up into however many instances you desclared at the start, it tries to split the videos as evenly as possible so that each instance has the same amount of work each, it does this be using for loops and using the built in copy function into FFmpeg + some math.

### Step 5 - Interpolation
This for me, is the simplest step, the reason being is because it is one line of code, since the FFmpeg team had inbuilt this feature into their program, all you have to do is just type the write command in, badda bing, badda boong, you have just increased the frame rate of a video.

### Step 6 - Stitching The Split Videos Back Together
This step as the name implies, stitches the split videos back together, I'm not going to explain how it works because it is hard to explain but relatively easy for your average programmer to understand, so you can just read the source code in algorithm.bat which is found in the externals folder.

### Step 7 - Cleaning Up The Workspace
This deletes all of the files that were just made including input, output, workspace and everything in those folders, the only thing that it didn't delete was the output video which would at this point no be in the output location.

## Suspended Sessions
### Step 1 - Reading The Settings
Since the program has already run before hand, it has not deleted the settings, so it will read the settings from the workspace/settings.txt file.

### Step 2 - Splicing Each Instances Workload
When you would have stopped the program before hand, FFmpeg would have stopped and saved the interpolated videos to make sure that if you wanted to watch them, they would still be able to play, which means that we can take the duration of the interpolated video and take that away from the duration of the input split video to get you the next section of the video that that instance was going to process, meaning that you can then continue from where you left off.

### Step 3 - Interpolation
This step is identical to step 5 of each individual step, the only difference being that the input video is not as long meaning that there is, overall, less workload.

### Step 4 - Concating The Split Split Videos
This step combines all of the split split videos into just the split video, this is important for the next step since stitching the split videos back together only combines the same amount of videos as how many instances you have and splitting the videos up even further has made the amount of split videos more than the amount of instances.

### Step 5 - Stitching The Split Videos Back Together
This step is identical to stitching the split videos back together from the each individual step section.

### Step 6 - Cleaning Up The Workspace
This step is identical to cleaning up the workspace from the each individual step section.

# Conclusion
That's it! If you want to read more into how the program works, you can just open up the source code and there will be a lot of comments in there explaining what everything does and why it does it.