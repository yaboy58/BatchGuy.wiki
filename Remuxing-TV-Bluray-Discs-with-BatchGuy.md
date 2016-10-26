## Remuxing Blu-ray discs with BatchGuy
In this tutorial, I will be showing you how to remux TV Show Blu-ray discs with BatchGuy

## Requirements
<ul>
<li>Windows 7, 8.1 x64 </li>
<li>Microsoft .Net Framework 4.5+</li>
<li>mkvmerge</li>
<li>eac3to</li>
<li>Ripped Blu-ray discs</li>
</ul>

## Tips Before Starting
<ul>
<li>Make sure you know the correct episode order of the TV Show you are encoding</li>
<li>Make sure you understand the audio and subtitle streams inside of the Blu-ray ie Commentary, SDH, Force Captions etc etc</li>
</ul>

## BatchGuy Tips
<ul>
<li>All BatchGuy Grids can be sorted by double-clicking the header row</li>
<li>The (.batchGuyEac3toSettings) file sits at the heart of BatchGuy, so ensure that you save this file after entering information on each screen</li>
</ul>

## Tutorial
1. Open up BatchGuy and choose Settings.  Ensure that all of the exe paths have been specified, choose a Remux Naming Convention Template, set your default BluRay Title Info audio input/output mappings, and defaults for audio and subtitle language and mkvemerge.
<br>
<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxBatchGuySettingsScreen.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxBatchGuySettingsScreen.png" alt="BatchGuy Settings Screen"></a>

2. Next, the main menu, choose Create eac3to Batch File

3. On the Create eac3to Batch File, choose the location where you would like to save your eac3to batch file

4. Choose whether you want BatchGuy to extract the files in a single directory or in a directory per playlist, based upon the episode number you specify <b><i>(for this tutorial, directory per playlist has been chosen)</i></b>

5. Check the Extract for Remux checkbox at the top of the screen and enter in the Series Name and all the other relevant informaton based upon the Remux Naming Convention Template you chose on the BatchGuy Settings Screen, the mkvemerge batch file location and the mkvmerge output directory 

6. Drag and Drop your Blu-ray discs onto the first grid and select the discs you would like to extract

7. On the Disc summary grid, select the summaries (episodes) you would like to extract 
<br>
<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxCreateEac3ToBatchFileScreen.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxCreateEac3ToBatchFileScreen.png" alt="Create eac3to Batch File Screen"></a>

8. Double-click each summary item (episode) on the Disc summary grid to open up the Blu-ray Title Info Screen

9. On the Blu-ray Title Info Screen, enter in the episode number <b><i>(you must tell BatchGuy what the correct episode numbers are)</i></b>

10. Enter in the episode name (optional)

11. Choose the video, audio, subtitles, chapters <i>(at least 1 of these must be chosen)</i> 

12. Enter the MKVToolNix Track Name, Language, Default Track Flag and Forced Track Flag on the right of the screen <b></i>(BatchGuy will attempt to set the language automatically based upon the eac3to information.  If you chose not to enable audio and subtitle language defaults, the English audio default track flag will be defaulted to "yes" and all other audio and subtitles will be defaulted to "no" and the forced track flag will be set to "no")</i></b> 

13. Next, if you need to add external subtitles, press the Add External Subtitle Button and choose the external subtitle language and spcify the location of the subtitle file and press save.  Once you have done thisa, press the update button on the bottom right of the BluRay Title Info Screen.  
<br>
![]()
<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxExternalSubtitlesScreen.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxExternalSubtitlesScreen.png" alt="Blu-ray Title Info Screen"></a>
<br><br>
<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxBlu-rayTitleInfoScreen.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxBlu-rayTitleInfoScreen.png" alt="Blu-ray Title Info Screen"></a>

14. On the Create eac3to Batch File Screen, save the (.batchGuyEac3toSettings) file by using the menu located at the upper left corner of the screen and then click the Create eac3to Batch File button and then click the Create mkvmerge Batch File menu items

15. Find the eac3to (.bat) file BatchGuy created and double-click it to start extracting the Blu-ray tracks
<br>
<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxEac3ToBatchFileDirectory.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxEac3ToBatchFileDirectory.png" alt="eac3to Batch File"></a>

16. After the Blu-ray files have been extracted, find the extracted files (in this example a directory per playlist) 
<br>
<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxEpisodeFoldersDirectory.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxEpisodeFoldersDirectory.png" alt="BatchGuy Episode Folders"></a>
<br><br>
<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxEpisodeFilesDirectory.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxEpisodeFilesDirectory.png" alt="BatchGuy Episode Files"></a>

17. Find the mkvmerge (.bat) file BatchGuy created and double-click it to start remuxing the Blu-ray tracks
<br>
<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxMKVMergeBatchFileDirectory.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxMKVMergeBatchFileDirectory.png" alt="mkvmerge Batch File"></a>

18. Once the mkvmerge (.bat) file has completed remuxing the Blu-ray files, navigate to the the directory that you chose to output the files and see the remuxed files 
<br>
<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxRemuxedFilesDirectory.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxRemuxedFilesDirectory.png" alt="BatchGuy Remuxed Files"></a>