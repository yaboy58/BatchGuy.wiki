## Remuxing Blu-ray discs with BatchGuy and MKVToolNixGUI
In this tutorial, I will be showing you how to remux Blu-ray discs with BatchGuy and MKVToolNixGUI.

## Requirements
<ul>
<li>Windows 7, 8.1 x64 </li>
<li>Microsoft .Net Framework 4.5+</li>
<li>MKVToolNixGUI v8.6.0+</li>
<li>eac3to</li>
<li>Ripped Blu-ray discs</li>
</ul>

## Tutorial
1. Open up BatchGuy and on the main menu, choose Create eac3to Batch File

2. On the Create eac3to Batch File, choose the location where you would like to save your eac3to batch file

3. Choose whether you want BatchGuy to extract the files in a single directory or in a directory per episode, based upon the episode number you specify <b><i>(for this tutorial, directory per episode has been chosen)</i></b>

4. Check the Extract for Remux checkbox at the top of the screen and enter in your remux naming conventions, the mkvemerge batch file location and the mkvmerge output directory 

5. Drag and Drop your Blu-ray discs onto the first grid and select the discs you would like to extract

6. On the Disc summary grid, select the summaries (episodes) you would like to extract 
![Create eac3to Batch File Screen](https://github.com/yaboy58/BatchGuy/blob/master/assets/HowToRemuxCreateEac3ToBatchFileScreen.png)

7. Double-click each summary item (episode) on the Disc summary grid to open up the Blu-ray Title Info Screen

8. On the Blu-ray Title Info Screen, enter in the episode number <b><i>(you must tell BatchGuy what the correct episode numbers are)</i></b>

9. Enter in the episode name (optional)

10. Choose the video, audio, subtitles and chapters <i>(at least 1 of these must be chosen)</i> and press the update button on the bottom right of the screen

11. Enter the MKVToolNix Track Name, Language, Default Track Flag and Forced Track Flag on the right of the screen <b></i>(BatchGuy will attempt to set the language automatically based upon the eac3to information.  The English audio default track flag will be defaulted to "yes" and all other audio and subtitles will be defaulted to "no" and the forced track flag will be set to "no")</i></b>.  
![Blu-ray Title Info Screen](https://github.com/yaboy58/BatchGuy/blob/master/assets/HowToRemuxBlu-rayTitleInfoScreen.png)

11. On the Create eac3to Batch File Screen, click the Create eac3to Batch File button on the bottom right of the screen

12. Find the (.bat) file BatchGuy created and double-click it to start extracting the Blu-ray tracks
![eac3to Batch File](https://github.com/yaboy58/BatchGuy/blob/master/assets/HowToRemuxEac3ToBatchFileDirectory.png)

13. After the Blu-ray files have been extracted, find the extracted files (in this example a directory per episode) 
![BatchGuy Episode Folders](https://github.com/yaboy58/BatchGuy/blob/master/assets/HowToRemuxEpisodeFoldersDirectory.png)
![BatchGuy Episode Files](https://github.com/yaboy58/BatchGuy/blob/master/assets/HowToRemuxEpisodeFilesDirectory.png)

14. Open up MKVToolNixGUI and drag and drop the contents of e01 into Files window <i>(tip: drag the (.mkv) file into the window first so the output file name will default to this file name)</i>
![MKVToolNixGUI Merge Screen](https://github.com/yaboy58/BatchGuy/blob/master/assets/HowToRemuxMKVToolNixGUIMergeScreen.png)

15. Enter in any relevant properties on the right, choose an output location and if want, you can select the Output tab and choose the Chapter file BatchGuy extracted for episode 01

16. Click the Add to job queue button at the bottom of the screen and repeat steps 14-15 for the other episodes

17. Once you have done this, press the job queue item on the left side of the screen and under the Job queue menu at the top, choose start all pending jobs
![MKVToolNixGUI Job Queue Screen](https://github.com/yaboy58/BatchGuy/blob/master/assets/HowToRemuxMKVToolNixGUIJobQueueScreen.png)

18. Once MKVToolNixGUI has finished, navigate to the remux output directory and see your remuxes
![Remuxed Files](https://github.com/yaboy58/BatchGuy/blob/master/assets/HowToRemuxRemuxFilesDirectory.png)
