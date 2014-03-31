To be clear: this bundle connects [Plex](http://www.plexapp.com) with [MythTV](http://mythtv.org). In order to use it, you need to download, install and configure these two great systems first.

Once this is achieved, get the bundle:

- Go to https://github.com/tschaumburg/MythRecordings.bundle/releases
- Pick the release you want - probably the newest.
- Click the "Source code (zip)" or "Source code (tar.gz)" button, depending on how you want it packaged

Then install it:

- **On Windows**: Unpack the zip file in `c:\users\<your-name>\AppData\Local\Plex Media Server\Plug-ins\`
- **On Mac:** I'm not sure, but I think bundles go into `~/Library/Application Support/Plex Media Server/Plug-ins`
- **On Ubuntu:** Unpack the archive into `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-ins`
- **On FreeBSD 9.X:** Unpack into `/usr/local/plexdata/Plex Media Server/Plug-ins/`
- **On other Linux flavours:** probably like Ubuntu, but look for a place with a load of other directories named `<something>.bundle`

**NOTE:** When you unpack the zip (or tar.gz) file, you need to ensure that the top-level directory is called "MythRecordings.bundle" (not "MythRecordings.bundle.0.2", or whatever your unpacking utility may have decided) - otherwise Plex will not recognize the directory as a plug-in! 

Restart the Plex server (so it picks up the new bundle):

- **On Windows:** There's a little Plex icon in the lower-right of your screen - right-click it and choose "exit". Then start Plex again from the Start-menu
- **On Mac:** No idea - you're on your own
- **On Ubuntu:** Run the command `sudo service plexmediaserver restart`
- **On other Linuxes:** Something similar

Testing that it works:

- Open you browser to the URL http://your-server-ip:32400/web, and you should see something like this:

           [[images/web1.png]]