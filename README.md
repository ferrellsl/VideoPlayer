# VideoPlayer

![alt text](https://github.com/ferrellsl/VideoPlayer/blob/main/screenshot.png?raw=true)

The installer for version 2.1.5 of this video player can be found in the release section of this repo.  It is a 64-bit MS Windows build. If your system complains about missing DLLs after installation, locate the vcredist_x64.exe file in the installation folder and run it to install the missing DLL files.

This player supports ATSC3.0/HEVC video and Dolby AC-4 audio streams by compiling the source code and linking it with an experimental version of ffmpeg that supports Dolby AC-4 audio.  Contact me if you'd like the sources for this experimental version of ffmpeg.

This player was created for people who are early adopters of the new north American ATSC3.0 broadcasting standard.  Most major US cities have conducted a rollout of this new broadcasting standard that supports 4K HEVC video with Dolby AC-4 audio, over-the-air (OTA) television broadcast streams.

For owners of SiliconDust HDHomeRun 4K tuners, viewing an ATSC3.0 video stream is as easy as entering the URL for a particular channel as found in your tuner's channel lineup.  I.e. http://x.x.x.x:5004/auto/vyyy.y  Replace the X's with the IP address of your tuner and replace the Y's with the channel number you want to watch.  Allow 10 to 15 seconds of buffering before the video/audio appears.

This player also supports playback from local files and from rtsp:// camera streams.  For password protected camera streams use this URL as a template for connecting to your camera: rtsp://admin:password@x.x.x.x:554/path-of-your-stream

For cameras not using authentication, use the following template: rtsp://x.x.x.x:554/path-of-your-stream

This player was built using QT5.6.  

Build steps for 64-bit Windows:
1. Open a Visual Studio x64 command prompt and run qmake.
2. Next, run nmake.
3. After a successful build, copy the ffmpeg DLL files into x64/Release folder.
4. Run the windeployqt command to ensure that all the QT DLL's and support files are included in the Release directory.
5. The resulting videoplayer.exe can be run for this directory or bundled with an installer.  See the releases section of the repo for a full installer.
6. After installing, if Windows complains about missing Visual C runtime files, locate vcredist_x64.exe inside the installation folder and run it to install the needed DLL's.

If you're looking for a version of Kodi that supports AC-4 audio, follow the link below:
https://github.com/ferrellsl/kodi-ac4/releases

Android, Linux and FireStick/FireTV builds are also located at the same link but the FireStick/FireTV build remains untested as I don't own either one.  If you have problems with them please leave a note in the "Issues" section of my Kodi repo.  The Windows and Android builds have been thoroughly tested and work well on many different systems.

Support: This build is shared as-is, for anyone it’s useful to. I can’t provide help with installing or configuring Kodi, skins or add-ons. For that, please use the Kodi forum (forum.kodi.tv). Bug reports about AC-4 audio itself are welcome as GitHub issues.

If you use a SiliconDust tuner just activate the bundled Direct-Tuner-PVR Add-On in Kodi's Add-Ons section and Kodi will automatically find your tuner, no need to install or configure  NextPVR or another DVR back-end at all. If you want unattended recording ability using the Direct-Tuner-PVR add-on,  install the Direct-Tuner-Recorder service ( found here:  https://github.com/ferrellsl/Direct-Tuner-Recorder ) on the the PC where you want to store your recordings first and Kodi will find it provided you've enabled the Direct-Tuner-PVR Add-On.  The Direct-Tuner-PVR add-on will also use your SiliconDust tuner's EPG guide data if you don't specify an XMLTV file but will happily use XMLTV files created by Schedules Direct or Zap2XML. Just point the Add-On to where it's located.

If you want a really comprehensive EPG guide, use OneGuide ( https://github.com/ferrellsl/OneGuide ).  It runs as a background service and builds an XMLTV guide file using your Gracenote credentials and the guide data from your HDHomeRun tuner to build a single XMLTV file that includes cover art and extended meta data.  To create a Gracenote account, go here: https://tvlistings.gracenote.com/grid-affiliates.html?aid=orbebb and create an account and give Gracenote your zip code so that you have a channel-lineup that OneGuide can use. 

If you're looking for a version of ffmpeg that supprts AC-4 audio, go here: https://github.com/ferrellsl/ffmpeg-ac4


