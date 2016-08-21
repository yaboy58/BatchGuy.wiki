## Remuxing Blu-ray discs with BatchGuy
In this tutorial, I will be showing you how to remux Blu-ray discs with BatchGuy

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

10. Choose the video, audio, subtitles and chapters <i>(at least 1 of these must be chosen)</i> 

11. Enter the MKVToolNix Track Name, Language, Default Track Flag and Forced Track Flag on the right of the screen <b></i>(BatchGuy will attempt to set the language automatically based upon the eac3to information.  The English audio default track flag will be defaulted to "yes" and all other audio and subtitles will be defaulted to "no" and the forced track flag will be set to "no")</i></b> and press the update button on the bottom right of the screen.  
![Blu-ray Title Info Screen](https://github.com/yaboy58/BatchGuy/blob/master/assets/HowToRemuxBlu-rayTitleInfoScreen.png)

11. On the Create eac3to Batch File Screen, click the Create eac3to Batch File button and then click the Create mkvmerge Batch File button on the bottom right of the screen

12. Find the eac3to (.bat) file BatchGuy created and double-click it to start extracting the Blu-ray tracks
![eac3to Batch File](https://github.com/yaboy58/BatchGuy/blob/master/assets/HowToRemuxEac3ToBatchFileDirectory.png)

13. After the Blu-ray files have been extracted, find the extracted files (in this example a directory per episode) 
![BatchGuy Episode Folders](https://github.com/yaboy58/BatchGuy/blob/master/assets/HowToRemuxEpisodeFoldersDirectory.png)
![BatchGuy Episode Files](https://github.com/yaboy58/BatchGuy/blob/master/assets/HowToRemuxEpisodeFilesDirectory.png)

14. Find the mkvmerge (.bat) file BatchGuy created and double-click it to start remuxing the Blu-ray tracks
![mkvmerge Batch File](https://github.com/yaboy58/BatchGuy/blob/master/assets/HowToRemuxMKVMergeBatchFileDirectory.png)

15. Once the mkvmerge (.bat) file has completed remuxing the Blu-ray files, navigate to the the directory that you chose to output the files and see the remuxed files 
![BatchGuy Remuxed Files](https://github.com/yaboy58/BatchGuy/blob/master/assets/HowToRemuxRemuxedFilesDirectory.png)