## Installation Guide Windows
The preparation process is quite difficult but very do-able. 

-For the windows installation download the repository as  a zip file and unpack it wherever suits best. 
\
-To begin with make sure you have the right libraries installed, to do this run (I did all this through Visual Studio Code)

```pip(3) -r install requriementsW.txt```

-Make sure that ffmpeg and youtube_dl have been installed. 

-Then head over to https://github.com/BtbN/FFmpeg-Builds/releases to grab the latest ffmpeg release. Unzip the file and run all three .exes in the \bin\ folder. Remember the file path of the three .exe files as you'll need to substitute it into the code here ... (only substitute the ffmpeg.exe file into the path the other two .exes are not needed unless you encounter the error as shown below)

```exc_path = "D:\\Bot\\ffmpeg\\bin\\ffmpeg.exe"```

That's the installation Tutorial. Its as easy as that!





## Errors
Some errors may occur once the bot is running. Here are some errors I encountered and how I fixed them

`Ffmprobe or Avprobe not found` 

You'll need to copy and paste the three .exe files  that came in the ffmpeg folder you unzipped into the python script path. Despite not being in English this tutorial [here](https://www.youtube.com/watch?v=ObuBysxtv9M) shows how to fix this problem. 