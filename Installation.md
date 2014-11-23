To be clear: this bundle connects [Plex](http://www.plexapp.com) with [MythTV](http://mythtv.org). In order to use it, you need to download, install and configure these two great systems first.

Once this is achieved, download, install and configure the plug-in.

If you're having problems with the installation, go to the [[Debugging]] page

### Download the plug-in
- Go to https://github.com/tschaumburg/MythRecordings.bundle/releases
- Pick the release you want - probably the newest.
- Click the "Source code (zip)" or "Source code (tar.gz)" button, depending on how you want it packaged

### Install the plug-in
- **On Windows**: Unpack the zip file in `c:\users\<your-name>\AppData\Local\Plex Media Server\Plug-ins\`
- **On Mac:** Navigate the downloaded folder prior to renaming it, search for DefaultPrefs.json file, open it and edit the "default": "192.168.2.10" with your server's IP address (ie. 192.168.1.2). Then rename the file to "MythRecordings.bundle" an place it in `~/Library/Application Support/Plex Media Server/Plug-ins`
- **On Ubuntu:** Unpack the archive into `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-ins`
- **On FreeBSD 9.X:** Unpack into `/usr/local/plexdata/Plex Media Server/Plug-ins/`
- **On other Linux flavours:** probably like Ubuntu, but look for a place with a load of other directories named `<something>.bundle`

**NOTE:** When you unpack the zip (or tar.gz) file, you need to ensure that the top-level directory is called "MythRecordings.bundle" (not "MythRecordings.bundle.0.3", or whatever your unpacking utility may have decided) - otherwise Plex will not recognize the directory as a plug-in! 

Restart the Plex server (so it picks up the new bundle):

- **On Windows:** There's a little Plex icon in the lower-right of your screen - right-click it and choose "exit". Then start the Plex server again from the Start-menu
- **On Mac:** Click on the Plex icon in the upper-right corner of your screen, select "Quit". Open the Applications folder and start Plex Media Server.
- **On Ubuntu:** Run the command `sudo service plexmediaserver restart`
- **On other Linuxes:** Something similar

###Configuring the plug-in
The plug-in needs to know the IP address of the MythTV backend. To do this, follow this procedure:

- Open the Plex web client by pointing your web browser at this address:
      http://your-plex-server-ip:32400/web
- Start the MythTV plug-in by clicking the MythTV icon
- Enter the configuration page by clicking the little gear icon in the top-left corner
- Enter the IP address of your MythTV backend server (note: if you run the Plex server and the MythTV backend on the same machine, you will either have to write 127.0.0.1 or the actual IP address - try it and see which works for you)

###Testing the plug-in
- Open you browser to the URL http://your-plex-server-ip:32400/web, and you should see something like this:
[[images/web1.png]]