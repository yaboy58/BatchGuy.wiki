## Remuxing Movie Blu-ray discs with BatchGuy
In this tutorial, I will be showing you how to remux movie Blu-ray discs with BatchGuy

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
<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxMoviesBatchGuySettingsScreen.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxMoviesBatchGuySettingsScreen.png" alt="BatchGuy Settings Screen"></a>

2. Next, on the main menu, choose Create eac3to Batch File

3. On the Create eac3to Batch File, choose the location where you would like to save your eac3to batch file

4. Choose whether you want BatchGuy to extract the files in a single directory or in a directory per playlist <b><i>(for this tutorial, directory per playlist has been chosen)</i></b>

5. Drag and Drop your Blu-ray discs onto the first grid and select the discs you would like to extract.  In this demo, we will be remuxing 2 movies

6. Check the Extract for Remux checkbox and check Is this Remux for a Movie checkbox 

7. Enter in the Movie Name and all the other relevant informaton based upon the Remux Naming Convention Template you chose on the BatchGuy Settings Screen, the mkvemerge batch file location and the mkvmerge output directory 

8. On the Disc summary grid, select the summaries (playlists) you would like to extract 

9. Double-click each summary item (movie) on the Disc summary grid to open up the Blu-ray Title Info Screen

10. On the Blu-ray Title Info Screen, enter in the movie number <b><i>(the only significance of this field is what order the movies will be processed)</i></b>

11. Choose the video, audio, subtitles, chapters <i>(at least 1 of these must be chosen)</i> 

12. Enter the MKVToolNix Track Name, Language, Default Track Flag and Forced Track Flag on the right of the screen for each playlist<b></i>(BatchGuy will attempt to set the language automatically based upon the eac3to information.  If you chose not to enable audio and subtitle language defaults, the English audio default track flag will be defaulted to "yes" and all other audio and subtitles will be defaulted to "no" and the forced track flag will be set to "no")</i></b> 

13. Next, if you need to add external subtitles, press the Add External Subtitle Button and choose the external subtitle language and spcify the location of the subtitle file and press save.  Once you have done this, press the update button on the bottom right of the BluRay Title Info Screen.  
<br>
<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxMoviesExternalSubtitlesScreen.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxMoviesExternalSubtitlesScreen.png" alt="Blu-ray Title Info Screen"></a>

<br><br>
<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxMoviesBlu-rayTitleInfoScreen.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxMoviesBlu-rayTitleInfoScreen.png" alt="Blu-ray Title Info Screen"></a>

14. Repeat steps 7-13 for each movie (playlist)
<br>
<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxMoviesCreateEac3ToBatchFileScreenMovie1.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxMoviesCreateEac3ToBatchFileScreenMovie1.png" alt="Create eac3to Batch File Screen - Movie 1"></a>
<br><br>
<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxMoviesCreateEac3ToBatchFileScreenMovie2.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxMoviesCreateEac3ToBatchFileScreenMovie2.png" alt="Create eac3to Batch File Screen - Movie 2"></a>

15. On the Create eac3to Batch File Screen, save the (.batchGuyEac3toSettings) file by using the menu located at the upper left corner of the screen and then click the Create eac3to Batch File menu item and then click the Create mkvmerge Batch File menu item

16. Find the eac3to (.bat) file BatchGuy created and double-click it to start extracting the Blu-ray tracks
<br>
<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxMoviesEac3ToBatchFileDirectory.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxMoviesEac3ToBatchFileDirectory.png" alt="eac3to Batch File"></a>

17. After the Blu-ray files have been extracted, find the extracted files (in this example a directory per playlist) 
<br>
<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxMoviesMovieFoldersDirectory.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxMoviesMovieFoldersDirectory.png" alt="BatchGuy Movie Folders"></a>
<br><br>
<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxMoviesMovie1FilesDirectory.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxMoviesMovie1FilesDirectory.png" alt="BatchGuy Movie 1 Files"></a>
<br><br>
<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxMoviesMovie2FilesDirectory.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxMoviesMovie2FilesDirectory.png" alt="BatchGuy Movie 2 Files"></a>


17. Find the mkvmerge (.bat) file BatchGuy created and double-click it to start remuxing the Blu-ray tracks
<br>
<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxMoviesMKVMergeBatchFileDirectory.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxMoviesMKVMergeBatchFileDirectory.png" alt="mkvmerge Batch File"></a>

18. Once the mkvmerge (.bat) file has completed remuxing the Blu-ray files, navigate to the the directory that you chose to output the files and see the remuxed files 
<br>
<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxMoviesRemuxedFilesDirectory.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToRemuxMoviesRemuxedFilesDirectory.png" alt="BatchGuy Remuxed Files"></a>