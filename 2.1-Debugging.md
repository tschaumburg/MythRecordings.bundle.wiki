If you have followed the installation instructions without success, this section will help you pinpoint the problem.


###Is Plex properly installed?
To test this, start your favourite Plex client - in this example, I'll use the web client:

[http://you-plex-server-IP:32400/web](http://you-plex-server-IP:32400/web)

- **Verify that you can stream a movie:** Open the My Movies section and select a movie to play
- **Verify that you can add a well-known channel plug-in:** Add the Apple Movie Trailers plugin
- **Verify that you can play a movie through a plug-in:** open the Apple Movie Trailers channel and play a trailer

If you get this far, your Plex installation seems OK.

If not, consult the Plex documentation, website and forums to find out what's wrong.


###Is MythTV properly installed?
This can be tested using any of the available MythTV clients, including the canonical MythTV frontend application

- **Verify that you can browse recordings:** ...
- **Verify that you can play back a recording:** ...
- **Verify that the MythTV services API is running:** Open the URL 
     [http://your-mythtv-backend-IP:6544/Dvr/GetRecordedList]
  You should get a long list of XML data like this:

    &lt;ProgramList xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" version="1.0" serializerVersion="1.1"&gt;
       &lt;StartIndex&gt;0&lt;/StartIndex&gt;
       &lt;Count&gt;955&lt;/Count&gt;
       &lt;TotalAvailable&gt;955&lt;/TotalAvailable&gt;
       &lt;AsOf&gt;2015-01-30T20:42:39Z&lt;/AsOf&gt;
       &lt;Version&gt;0.27.20140323-1&lt;/Version&gt;
       &lt;ProtoVer&gt;77&lt;/ProtoVer&gt;
       &lt;Programs&gt;
          &lt;Program&gt;
             &lt;StartTime&gt;2012-03-31T13:41:56Z&lt;/StartTime&gt;
             &lt;EndTime&gt;2012-03-31T14:00:00Z&lt;/EndTime&gt;
             &lt;Title&gt;Unknown&lt;/Title&gt;
             &lt;SubTitle/&gt;
             &lt;Category/&gt;
             &lt;CatType/&gt;
             &lt;Repeat&gt;false&lt;/Repeat&gt;
             &lt;VideoProps&gt;0&lt;/VideoProps&gt;
             &lt;AudioProps&gt;0&lt;/AudioProps&gt;
             &lt;SubProps&gt;0&lt;/SubProps&gt;
             &lt;SeriesId/&gt;
             ...

If you get this far, MythTV is installed OK too.

If not, consult the MythTV documentation.

Note: you should ideally run these tests from the machine running the Plex server (otherwise you won't discover e.g. router problems preventing you Plex server from seing your MythTV backend)


###Is the MythTV plugin correctly installed?
This will test if the MythTV bundle has been downloaded and unpacked in the proper location.

Using the Plex web client (open [http://your-plex-server-IP:32400/web](http://your-plex-server-IP:32400/web)), you should see the MythTV icon under channels:

[[images/web1.png]]

If you get this far, your bundle has been correctly unpacked, placed in the proper location, and the Plex server has noticed it (but it hasn't actually run it yet).

If not:

- **Check the installation location:** compare the locatin and directory structure of the installed bundle to other working bundles.
- **Check ownership and permissions:** Again, compare to other working bundles
- **Check the Plex server log files:** ....
- **Check the bundle log files:** .... 


###Can the MythTV plug-in run?
In the Plex web client, click the MythTV icon. You should get an image like this:

[[images/web2.png]]

If you get this far, the Plex server is able to run the Python code inside the plug-in bundle (but the plug-in hasn't actually communicated with the MythTV backend yet)

If not

- **Check the bundle log files:** ...


###Can the MythTV plug-in communicate with the MythTV backend?
In the Plex web client, open e.g. "Recordings by date". You should get a view like this:

[[images/web3.png]]

If you get this far, the MythTV plugin can communicate with the MythTV backend using the services API.

If not

- **Check the channel configuration:** 
   - Go to http://you-Plex-server-IP:32400/web
   - Open the MythTV channel
   - Click the settings icon (the little white-on-orange gear icon in the top-right corner)
   - Verify that the IP address of the MythTV backend is correctly set
- **Check the bundle log files:** ...


###Can Plex play the recordings?
In the "Recordings by date" list opened above, select a recording. You should see an image like this:

[[images/web4.png]]

Click the "Play" button. If the recording plays, everything seems to work!

If not

- **Check recordings from other channels:** sometimes (e.g. if you use a HDHomerun tuner) MythTV copies the digital contents verbatim into the recorded .mpg file, without transcoding it. So the playback problem MAY be channel specific
- **Check the channel log files:** ....