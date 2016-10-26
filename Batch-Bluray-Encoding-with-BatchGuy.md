## Batch Blu-ray encoding with BatchGuy
In this tutorial, I will be demonstrating how to use BatchGuy to help assist you in encoding Blu-rays.

## Requirements
<ul>
<li>Windows 7, 8.1 x64 </li>
<li>Microsoft .Net Framework 4.5+</li>
<li>eac3to</li>
<li>vfw4x264</li>
<li>x264 <i>(<b>needs to be in the same directory as vfw4x264</b>)</i></li>
<li>AviSynth 2.5+ and all relevant plugins</li>
<li>mkvmerge</li>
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
1. Open up BatchGuy and choose Settings.  Ensure that all of the exe paths have been specified, set your default BluRay Title Info audio input/output mappings, and defaults for audio and subtitle language and mkvemerge.  Once you are done, use the menu located at the top left corner of the screen to save your settings.
<br>
<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToBatchEncodeBatchGuySettingsScreen.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToBatchEncodeBatchGuySettingsScreen.png" alt="BatchGuy Settings Screen"></a>

2. Open up BatchGuy and choose Create eac3to Batch File
<ul>
<li>On the Create eac3to Batch File Screen, choose the location where you want to save the eac3to (.bat) file</li>
<li>Next, choose the directory where you want eac3to to output the extracted files <b><i>(for this tutorial, I will be choosing Directory Per Playlist)</i></b></li>
<li>Next, choose the directory where you want the mkvmerge batch file to be created and the mkvemerge output directory</i></b></li>	
<li>Next, drag and drop your Blu-ray discs onto the first grid</li>
<li>Now, check the Is Selected checkbox of the Blu-ray discs that contains the tracks you would like to extract</li>
<li>When you click on a Blu-ray disc, this will load the summary (episode) information on the Disc Summary grid</li>
<li>On the Disc Summary grid, check the Is Selected checkbox of the summary items you wish to extract</li>
<li>Next, double-click on each summary item selected to view the Blu-ray Title Info Screen</li>
</ul>

3. On this screen, you will enter the episode number <b><i>(you must tell BatchGuy the correct episode number)</i></b> and select video, audio, subtitles, chapters and specify mkvmerge options.  You can also add external subtitles but you probably want to do this later in the work flow.  After you have entered all relevant information, press the update button
<br>
<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToBatchEncodeBlu-rayTitleInfoScreen.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToBatchEncodeBlu-rayTitleInfoScreen.png" alt="Blu-ray Title Info Screen"></a>

4. After you have completed entering all the summary item information, save the information by using the menu at the upper left part of the screen.  You will use the (.batchGuyEac3toSettings) throughout the BatchGuy encoding work flow.  After you have saved the information on the screen, press the Create eac3to Batch File and Create eac3to Batch File Screen menu items
<br>
<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToBatchEncodeCreateEac3ToBatchFileScreen.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToBatchEncodeCreateEac3ToBatchFileScreen.png" alt="Create eac3to Batch File"></a>

5. Find the eac3to (.bat) file BatchGuy created and double-click it to start extracting the Blu-ray tracks
<br>
<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToBatchEncodeEac3ToBatchFileDirectory.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToBatchEncodeEac3ToBatchFileDirectory.png" alt="eac3to Batch File"></a>

6. After the eac3to (.bat) file completes, you should see folders named episode01, episode02 etc etc containing the extracted Blu-ray tracks
<br>
<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToBatchEncodeEpisodeFolders.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToBatchEncodeEpisodeFolders.png" alt="Episode Folders"></a>
<br><br>
<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToBatchEncodeInsideEpisodeFolder.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToBatchEncodeInsideEpisodeFolder.png" alt="Inside Episode Folder"></a>

7. As an encoder, you will want to test different AviSynth and x264 settings on a sample of one of the video tracks, for brevity, this step will be skipped

8. Once you have an idea of what AviSynth and x264 settings you want to apply to all the videos, from the main menu, choose Create AviSynth Files

9. The Create AviSynth Files Screen will be disabled when you first open the screen.  You will want to use the menu located in the upper left part of the screen or drag and drop the (.batchGuyEac3toSettings) file that you saved on the Create eac3to Batch File Screen to load the screen

10. Once the screen has loaded, select the directory where you want the (.avs) files to be saved.  The Directory Type, (.mkv) Files Directory and Number of Files are already filled in based upon the information you provided on the Create eac3to Batch File Screen.  We chose Directory Per Playlist on the Create eac3to Batch File Screen, so when you start encoding your files, BatchGuy will expect to find the folder structure <b><i>output_directory\episode##</i></b> and a file <b><i>video##.mkv</i></b>.  If I would have chosen Single Directory on the Create eac3to Batch File Screen, BatchGuy would have expected to find a file <b><i>video##.mkv</i></b> in the eac3to output directory root.  

11. If you have installed the ffms2 Avisynth plugin and set the exe location in the Settings Screen, you can also choose to make a ffindex batch file.  This batch file will create ffindex files that FFVideoSource uses for each episode.  

12. Now, select a Video Filter and enter in AviSynth scripts into the AviSynth Template, save the (.batchGuyEac3toSettings) file and press the Create AviSynth (.avs) Files and Create ffindex Batch File (optional) menu items.  You should now see(.avs) files created in the directory you chose.
<br><br>
<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToBatchEncodeCreateAviSynthFilesScreen.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToBatchEncodeCreateAviSynthFilesScreen.png" alt="Create AviSynth Files Screen"></a>
<br><br>

<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToBatchEncodeAviSynthFiles.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToBatchEncodeAviSynthFiles.png" alt="AviSynth Files"></a>
<br><br>

<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToBatchEncodeAviSynthScript.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToBatchEncodeAviSynthScript.png" alt="AviSynth Script"></a>

13. Next, on the main menu, select Create x264 Batch File

14. The Create x264 Batch File Screen will be disabled when you first open the screen.  You will want to use the menu located in the upper left part of the screen or drag and drop the (.batchGuyEac3toSettings) file that you saved on the Create eac3to Batch File Screen to load the screen

15. Once the screen has loaded, choose the directory where you would like to save the x264 batch file

16. Next, if you want the x264 (.log) files to go to a different directory, just check 
the Save (.log) file to a different directory checkbox and specify the directory.  I chose Directory Per Playlist on the Create eac3to Batch File Screen, so the (.mkv) and (.log) files would go into <b><i>output_directory\episode##</i></b>.  

17. Next, specify if you want BatchGuy to ignore internal subtitles when creating the mkvmerge file.  When this option is checked, even if the internal subtitles on the BluRay Title Info Screen is checked, it will be ignored when the mkvemerge batch file is created.  Most people use software to OCR the internal Blu-ray PGS subtitles and will want to use those instead of the internal subtitles

18. Next, drag and drop the (.avs) files BatchGuy created using the Create AviSynth Files Screen onto the grid.  In the Encode Name Column on the grid, enter the name of each episode, which will serve as the rendered (.mkv) and (.log) files.  After you have entered the Encode Name, select the Blu-ray Episode Number that you specified on the BluRay Title Info Screen to associate the (.avs) file with the correct episode (<b><i>The Blu-ray Episode Number drop down is based upon how many Playlists you selected on the Create eac3to Batch File Screen</i></b>)

19. Next, if you need to add external subtitles, double-click on each episode to open the BluRay Title Info Screen.  Once the BluRay Title Info Screen is up, click on the Add External Subtitle button to open the External Subtitle Screen.  Enter the external subtitle language and specify the location of the external subtitle and press the save button.    On the BluRay Title Info Screen, enter in the appropriate mkvmerge options for the external subtitle.
<br>
<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToBatchEncodeExternalSubtitlesScreen.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToBatchEncodeExternalSubtitlesScreen.png" alt="External Subtitles Screen"></a>
<br><br>

<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToBatchEncodeBluRayTitleInfoScreenWithExternalSubtitlesScreen.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToBatchEncodeBluRayTitleInfoScreenWithExternalSubtitlesScreen.png" alt="BluRay Title Info Screen with External Subtitles"></a>

20. Next, enter the x264 scripts in the x264 Template text box and choose an x264 encode type.  These x264 settings will be applied to every (.avs) script in the batch.  When you are done, save the (batchGuyEac3toSettings) file and press the Create x264 Batch File and Create mkvmerge Batch File menu items.  Navigate to the directory where the x264 batch file was created and double-click it to start encoding the batch
<br>
<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToBatchEncodeCreateX264BatchFileScreen.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToBatchEncodeCreateX264BatchFileScreen.png" alt="Create x264 Batch File Screen"></a>
<br><br>
<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToBatchEncodeX264BatchFile.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToBatchEncodeX264BatchFile.png" alt="x264 Batch File"></a>

21. After the x264 batch file has completed, you should see x264 rendered (.mkv) and (.log) files in the output directory you chose.  
<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToBatchEncodeEncodeAndLogFiles.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToBatchEncodeEncodeAndLogFiles.png" alt="Encode and Log Files"></a>

22. Next, navigate to the directory where the mkvmerge batch file was created and double-click it to start the mkvmerge muxing process.  After the mkvmerge batch file completes, you should see the muxed (.mkv) files in the mkvmerge output directory you specified on the Create eac3to Batch File Screen
<br>
<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToBatchEncodeMKVMergeBatchFile.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToBatchEncodeMKVMergeBatchFile.png" alt="mkv Batch File"></a>
<br>
<a href="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToBatchEncodeMKVMergeFiles.png"><img src="https://raw.githubusercontent.com/yaboy58/BatchGuy/master/assets/HowToBatchEncodeMKVMergeFiles.png" alt="x264 Batch File"></a>