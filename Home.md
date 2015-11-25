## Overview
 **BatchGuy**, in a nutshell allows you to choose ripped Blu-ray dics on your hard drive, pick the chapters, video, audio and subtitles, specify what episode number they are and will create a batch file (.bat) that you can run to extract all the streams.  The streams will be placed in directory of your choosing.  If you chose to save the streams to a single directory, all the files will be extracted to one directoy.  If you chose to save to a directory per episode, the files will be extracted to the directory you chose plus the episode number you gave it ie e01, e02 etc etc.


After you have extracted all of your files, BatchGuy will allow you create AviSynth Script files (.avs) for all of your extracted video streams (.mkv).  You just tell BatchGuy where you would like to output the scripts, specify some limited AviSynth syntax for each video ie cropping, resizing etc etc and how many video streams (.mkv) you have.  BatchGuy will then create an AviSynth Script file for each video stream ie encode01.avs, encode02.avs etc etc and each script file will have the same AviSynth syntax.

<b>The video stream (.mkv) location for the video filter you choose will be set to:</b>
* <i>output_directory_selected\exx\videoxx.mkv</i>, for <u>Directory Per Episode</u>
* <i>output_directory_selected\videoxx.mkv</i>, for <u>Single Directory</u>


Next, BatchGuy will allow you to drag and drop AviSynth scripts (.avs) into the application.  The user can then associate each AviSynth Script file with a title the user enters.  After this, the user can specify x264 settings to apply to all video streams (.mkv) and create a batch file (.bat) that the user can run to encode all extracted videos (.mkv), using the AviSynth scripts created (.avs) and the x264 settings specified.  

<b>x264 --output and log parameters will be set to:</b>
* <i>output_directory_selected\exx\encode_name_specified.mkv</i> and <i>output_directory_selected\exx\encode_name_specified.log</i>, for <u>Directory Per Episode</u>
* <i>output_directory_selected\encode_name_specified.mkv</i> and <i>output_directory_selected\encode_name_specified.log</i>, for <u>Single Directory</u>


Many encoders like to view and/or save summary x264 (.log) information but if you have 26 episodes worth of (.log) files as an example, it is very tedious to compile all of this informmation yourself.  The x264 Log File Selection and Summary Display Screens makes this task a breeze.  Just drag and drop your x264 (.log) files into the selection grid and press the <i>"view logs"</i> button and BatchGuy will grab the I, P, B Frame, Consecutive B-Frames and Encoded Frames sections of each of the x264 log files in your batch and display it.  You can then modify the text and copy it to your clipboard.

## Blu-ray Encoder Work Flow
Blu-ray encoders typically follow a specific worflow when encoding.  The workflow can be generally described as follows:

1. Extract Blu-ray tracks
2. Test different x264 and AviSynth settings on a sample of the extracted video
3. Create AviSynth scripts for each extracted video
4. Create x264 scripts for each extracted video

## Remuxing Blu-ray Discs
Coming soon!

## The Application
* [Menu Screen](#menu-screen)
* [Settings Screen](#settings-screen)

## Menu Screen
Coming soon!

## Settings Screen
Coming soon!

## Installation
Coming soon!

## Requirements
Coming soon!