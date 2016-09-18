## Overview
 **BatchGuy**, in a nutshell allows you to choose ripped Blu-ray dics on your hard drive, pick the chapters, video, audio and subtitles, mkvmerge options, specify what episode number they are and will create a eac3to batch file (.bat) that you can run to extract all the streams.  The streams will be placed in directory of your choosing.  If you chose to save the streams to a single directory, all the files will be extracted to one directoy.  If you chose to save to a directory per episode, the files for each episode will be extracted to the directory you chose and inside of a folder named "e" plus the episode number the user specified for the Blu-ray title using the Blu-ray Title Information Screen ie e01, e02 etc etc.


After you have extracted all of your files, BatchGuy will allow you create AviSynth Script files (.avs) for all of your extracted video streams (.mkv).  You just tell BatchGuy where you would like to output the scripts, specify some limited AviSynth syntax for each video ie cropping, resizing etc etc and how many video streams (.mkv) you have.  BatchGuy will then create an AviSynth Script file for each video stream ie video01.avs, video02.avs etc etc and each script file will have the same AviSynth syntax.

<b>The video stream (.mkv) location for the video filter you choose will be set to:</b>
* <i>output_directory_selected\exx\videoxx.mkv</i>, for <u>Directory Per Episode</u>
* <i>output_directory_selected\videoxx.mkv</i>, for <u>Single Directory</u>


Next, BatchGuy will allow you to drag and drop AviSynth scripts (.avs) into the application.  The user can then associate each AviSynth Script file with a title the user enters.  After this, the user can specify x264 settings to apply to all video streams (.mkv) and create a batch file (.bat) that the user can run to encode all extracted videos (.mkv), using the AviSynth scripts created (.avs) and the x264 settings specified.  

<b>x264 --output and log parameters will be set to:</b>
* <i>output_directory_selected\exx\encode_name_specified.mkv</i> and <i>output_directory_selected\exx\encode_name_specified.log</i>, for <u>Directory Per Episode</u>
* <i>output_directory_selected\encode_name_specified.mkv</i> and <i>output_directory_selected\encode_name_specified.log</i>, for <u>Single Directory</u>


Many encoders like to view and/or save summary x264 (.log) information but if you have 26 episodes worth of (.log) files as an example, it is very tedious to compile all of this informmation yourself.  The x264 Log File Selection and Summary Display Screens makes this task a breeze.  Just drag and drop your x264 (.log) files into the selection grid and press the <i>"view logs"</i> button and BatchGuy will grab the I, P, B Frame, Consecutive B-Frames and Encoded Frames sections of each of the x264 log files in your batch and display it.  You can then modify the text and copy it to your clipboard.

## Blu-ray Encoder Work Flow
Blu-ray encoders typically follow a specific workflow when encoding.  The workflow can be generally described as follows:

1. Extract Blu-ray tracks
2. Test different x264 and AviSynth settings on a sample of the extracted video
3. Create AviSynth scripts for each extracted video
4. Create x264 scripts for each extracted video

From this point of view, the encoder will generally not care what the extracted Blu-ray track names are as long as the tracks can be identified ie video01.mkv, chapters01.txt.  It is not until the x264 scripts are created that the encoder will care about the name of the encoded video files.

For these reasons, this is why you should view BatchGuy as an encoding workflow process.  BatchGuy will name the extracted Blu-ray tracks and AviSynth files for you as the encoder goes through the encoding workflow.  Once the encoder is ready to encode the extracted video files, the encoder can use the Create x264 Batch File Screen to specify the encoded video and x264 (.log) file names.

Also, this is why when you use the Create eac3to Batch File Screen and Create AviSynth Files Screen you need to choose the same output directory and output directory option for both screens.  For example, if you chose Directory Per Episode on the Create eac3to Batch File Screen, you will need to choose Directory Per Episode and the same output directory on the Create AviSynth Files Screen because BatchGuy will expect to find the files it extracted in the individual episode directories ie e01, e02, e03 etc etc.

## Remuxing Blu-ray Discs
BatchGuy was created to assist encoders with batch encoding of Blu-ray discs.  For now, BatchGuy will not have any feature that integrates with MKVMerge.  The main issue is that BatchGuy doesn't want to be a substitute for MKVMergeGUI when MKVMergeGUI already has a batch feature for muxing extracted Blu-ray disc tracks.

However, remuxers can use the Create eac3to Batch File and Blu-ray Title Info Screens to extract Blu-ray tracks and specify the naming convention that should be used for each track and the specify the name for each episode to make it easier to remux the files using a tool such as MKVMergeGUI.  Remuxers just need to check the Extract For Remux checkbox on the screen and enter information such as season name, season number etc etc and tracks will be extracted and saved based upon the information entered.

## The Application
* [Menu Screen](#menu-screen)
* [Settings Screen](#settings-screen)
* [Create Eac3to Batch File Screen](#create-eac3to-batch-file-screen)
* [Blu-ray Title Info Screen](#blu-ray-title-info-screen)
* [Create AviSynth Files Screen](#create-avisynth-files-screen)
* [Create x264 Batch File Screen](#create-x264-batch-file-screen)
* [x264 Log File Selection Screen](#x264-log-file-selection-screen)

## Menu Screen
This is the main screen and allows the user to navigate to each screen.  The items on the menu are ordered based upon the natural steps the user would perform in order ie extract streams from Blu-ray disc(s), create (.avs) files and then apply x264 encode settings.

## Settings Screen
This screen allows the user to save the location of executables like eac3to and vfw4x264.  Certain screens require these settings to be set before you can use them.

## Create Eac3to Batch File Screen
Using eac3to.exe, this screen is used to load ripped Blu-ray disc(s) information and allows the user to pick which Blu-ray summary items they want to rip.  After all relevant information is chosen on this screen and the Blu-ray Title Info Screen, this screen will output a (.bat) file that will have the eac3to arguments to extract all the streams chosen.  

It will place each "episode" in its own folder if the user chose to <i>"Directory Per Episode"</i>, denoted as exx ie e01, e02, etc etc or in a single directory if the user chose <i>"Single Directory"</i>.  Video files will be denoted as videoxx.mkv, chapters will be chapterxx.txt, subtitles will be the languagexx.sup and audio will be languagexx and the correct audio extension ie english01.ac3.

## Blu-ray Title Info Screen
When the user double-clicks on an item in the Disc Summary Grid on the Create Eac3to Batch File Screen, the user will be presented with this screen.  This screen allows the user to select video, audio, subtitle and chapter information they would like to extract.

## Create AviSynth Files Screen
This screen will allow the user to apply global AviSynth settings to each episode.  It has very limited AviSynth scripting and FFVideoSource is the default video filter.  The user will specify the location that the (.avs) files will be created, the number of files (episodes) and can enter AviSynth scripting.  Each (.avs) file will point the FFVideoSource video location as <i>"output_directory_selected\exx\encodexx.mkv"</i>.  The (.avs) files the user creates will have the naming convention of video01.avs, video02.avs etc etc.

## Create x264 Batch File Screen
This screen allows the user to associate (.avs) files created with encode names and to apply global x264 settings to each (.avs) file.  The user does this by dragging and dropping the (.avs) files that they created on the Create AviSynth Files Screen onto the x264 Batch File Screen Grid and entering in an encode name for each (.avs) file in the grid.  The encode name is used for the x264 video and log file output names during encoding.  When the user chooses to create the (.bat) file, a (.bat) file will be created containing x264 settings for each (.avs) file.

## x264 Log File Selection Screen
This screen allows the user to drag and drop x264 (.log) files onto the grid.  The user can choose some simple bbcode formatting and view the I, P, B, Consecutive-B Frames and Encoded Frames section of each x264 (.log) file, modify the information and copy it to the clipboard.

## Installation
Unzip the BatchGuy folder to any location of your choosing.  With the introduction of BatchGuy Version 1.2, the user can save settings, so it is best to keep the BatchGuy.exe in the BatchGuy folder, which is where the settings file <i>(config.batchGuySettings)</i> and the error log will be saved.  However, a shortcut to the BatchGuy.exe can be placed anywhere.

## Requirements
* Windows 7, 8.1 x64
* Microsoft .Net Framework 4.5+
* eac3to
* vfw4x264
* x264
* AviSynth 2.5+ and all relevant plugins