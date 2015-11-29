## Batch Blu-ray encoding with BatchGuy
In this tutorial, I will be demonstrating how to use BatchGuy to help assist you in encoding Blu-rays.

## Requirements
<ul>
<li>Windows 7, 8.1 x64 </li>
<li>Microsoft .Net Framework 4.5+</li>
<li>eac3to</li>
<li>vfw4x264</li>
<li>x264</li>
<li>AviSynth 2.5+ and all relevant plugins</li>
<li>Ripped Blu-ray discs</li>
</ul>

## Tutorial 

1. Open up BatchGuy and choose Create eac3to Batch File

2. On the Create eac3to Batch File Screen, choose the location where you want to save the eac3to (.bat) file

3. Next, choose the directory where you want eac3to to output the extracted files <b><i>(for this tutorial, I will be choosing Directory Per Episode)</i></b>

4. Next, drag and drop your Blu-ray discs onto the first grid

5. Now, check the Is Selected checkbox of the Blu-ray discs that contains the tracks you would like to extract

6. When you click on a Blu-ray disc, this will load the summary (episode) information on the Disc Summary grid

7. On the Disc Summary grid, check the Is Selected checkbox of the summary items you wish to extract

8. Next, double-click on each summary item selected to view the Blu-ray Title Info Screen

9. On this screen, you will enter the episode number <b><i>(you must tell BatchGuy the correct episode number)</i></b> and select video, audio, subtitles and chapters and press the update button
![Blu-ray Title Info Screen](https://github.com/yaboy58/BatchGuy/blob/master/assets/HowToBatchEncodeBlu-rayTitleInfoScreen.png)

10. After you have completed entering all the summary item information, press the Create eac3to Batch File button at the bottom of the Create eac3to Batch File Screen
![Create eac3to Batch File](https://github.com/yaboy58/BatchGuy/blob/master/assets/HowToBatchEncodeCreateEac3ToBatchFileScreen.png)

11. Find the eac3to (.bat) file BatchGuy created and double-click it to start extracting the Blu-ray tracks
![eac3to Batch File](https://github.com/yaboy58/BatchGuy/blob/master/assets/HowToBatchEncodeEac3ToBatchFileDirectory.png)

12. After the eac3to (.bat) file completes, you should see folders named e01, e02 etc etc containing the extracted Blu-ray tracks
![Episode Folders](https://github.com/yaboy58/BatchGuy/blob/master/assets/HowToBatchEncodeEpisodeFolders.png)

13. As an encoder, you will want to test different AviSynth and x264 settings on a sample of one of the video tracks, for brevity, this step will be skipped

14. Once you have an idea of what AviSynth and x264 settings you want to apply to all the videos, from the main menu, choose Create AviSynth Files

15. On this screen, select the directory where you want the (.avs) files to be saved

16. Next, tell BatchGuy what directory the Create eac3to Batch File Screen extracted the (.mkv) files.  We chose Directory Per Episode on the Create eac3to Batch File Screen, so on this screen, we will choose the same option
and the same directory.  BatchGuy expects to find the folder structure <b><i>output_directory\e##\video##.mkv</i></b>.  If we would have selected Single Directory on the Create eac3to Batch File Screen, we would choose Single 
Directory on this screen

17. Now, enter in the number of episodes, select a Video Filter and enter in AviSynth scripts into the AviSynth Template and press the Create AviSynth (.avs) Files button at the bottom right of the screen.  You should now see
(.avs) files created in the directory you chose.
![Create AviSynth Files Screen](https://github.com/yaboy58/BatchGuy/blob/master/assets/HowToBatchEncodeCreateAviSynthFilesScreen.png)
![AviSynth Files](https://github.com/yaboy58/BatchGuy/blob/master/assets/HowToBatchEncodeAviSynthFiles.png)

18. Next, on the main menu, select Create x264 Batch File

19. On the Create x264 Batch Screen, choose the directory where you would like to save the x264 batch file

20. Next, select whether you want x264 to output the encode (.mkv) file and (.log) file in a Single Directory or a Directory Per Episode.  If you want the (.log) files to go to a different directory, just check 
the Save (.log) file to a different directory checkbox and specify the directory.  I have chosen Single Directory and the same directory as I chose on the other screens.  If I had chosen Directory Per Episode and the same
directory as I did on the other 2 screens, the (.mkv) and (.log) files would go into <b><i>output_directory\e##</i></b>.

21. Next, drag and drop the (.avs) files BatchGuy created using the Create AviSynth Files Screen onto the grid.  In the Encode Name Column on the grid, enter the name of each episode, which will serve as the rendered (.mkv) and
(.log) files

22. After you have entered an Encode Name for each (.avs) file, enter the x264 scripts in the x264 Template text box and choose an x264 encode type.  These x264 settings will be applied to every (.avs) script in the batch.  When you are done, press the Create x264 Batch File button at the bottom right of the screen.  Navigate to the directory where the x264 batch file was created and double-click it to start encoding the batch
![Create x264 Batch File Screen](https://github.com/yaboy58/BatchGuy/blob/master/assets/HowToBatchEncodeCreateX264BatchFileScreen.png)
![x264 Batch File](https://github.com/yaboy58/BatchGuy/blob/master/assets/HowToBatchEncodeX264BatchFile.png)

23. After the x264 batch file has completed, you should see x264 rendered (.mkv) and (.log) files in the output directory you chose.  You can use a program such as MKVTooNixGUI to mux the encodes (.mkv) with the audio, subtitles and chapers you extracted using BatchGuy.  You can use a program such as Subtitle Edit or DvdSubExtractor to OCR the extracted (.sup) subtitle files to convert them to (.srt)
![Encode and Log Files](https://github.com/yaboy58/BatchGuy/blob/master/assets/HowToBatchEncodeEncodeAndLogFiles.png)