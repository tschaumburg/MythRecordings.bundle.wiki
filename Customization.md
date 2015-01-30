There are a number of ways you can customize the appearance and behaviour of the MythRecordings channel

##Channel settings

The channel settings can be viewed and edited by clicking the "Preferences" icon on the start page:

[[images/Customization/Preferences.png]]

###MythTV server address
The most basic configuration is the hostname or IP address of the MythTV server.

The second part is the portnumber that the MythTV services API can be found on - this can almost always be
left at the default 6544, unless you've done some active tinkering with your MythTV setup.

Whenever you change and save any settings, the MythRecordings plugin will test that it can reach the
MythTV server using the provided host-and-port. If it fails, you'll see a message box like this:

[[images/Customization/Preferences_NoConnection.png]]

It will also retrieve the version number of the MythTV server, and warn you if it's unsupported:

[[images/Customization/Preferences_VersionMismatch.png]]


###Cache time

The MythRecordings plugin reads the entire list of recordings whenever you navigate to a new screen.

To reduce the load on the MythTV server, all data retrieved is cached for a default of 2 minutes - so if you
are waiting eagerly for a recording to finish, you may want to reduce this number.

Or you may want to improve performance by increasing the number.


###Optional sub-channels

In addition to the by-title, by-recording-date and by-category browsing options described in [Features|Features], two more
browsing options can be enabled: by-channel-name and by-recording-group.

Browsing by channel name will organize the recordings by channel first, then by recording date.

Recording groups are a MythTV concept, and browsing by them will probably only be useful to developers and MythTV experts

###MythTV master backend override

This is a very technical MythTV setting - if you don't already know it, you probably don't care.

For reference, see the [[MythTV user manual|http://www.mythtv.org/wiki/User_Manual:Detailed_configuration_Backend#Miscellaneous_Settings]]

##Translation

At the time of this writing, the MythRecordings plug-in is available in English and Danish.

If you want to provide a 
translation to your favourite language, you'll need to

- Find the place where the MythRecordings.bundle directory is located (see [[How do I find the Plug-Ins folder?|https://support.plex.tv/hc/en-us/articles/201106098-How-do-I-find-the-Plug-Ins-folder-]])
- Find the file MythRecordings.bundle/Contents/Strings/en.json
- Copy the file to xx.json (where xx is the ISO code for your language - see the [[Plex Framework Documentation|https://dev.plexapp.com/docs/bundles/directories.html]] for details on naming
your language file)
- Open the file, change the texts and save
- Restart the Plex server

After you're done, you should consider submitting your language file to the 
[[MythRecordings repository|https://github.com/tschaumburg/MythRecordings.bundle]] on GitHub.

Note: the texts you translate are the hardcoded channel texts. The texts that MythTV collect from EPG providers or DVB data streams - such as the titles
and descriptions of recordings - are not translated.

##Icons and backgrounds
In addition to texts, you can also change the icons and backgrounds displayed by the channel.

Most of these can be found in the directory MythRecordings.bundle/Contents/Resources (see [[How do I find the Plug-Ins folder?|https://support.plex.tv/hc/en-us/articles/201106098-How-do-I-find-the-Plug-Ins-folder-]]).

###Static image set
The resource directory should always contain the following image files:

    mythtv-background.png
    by-category-background.png
    by-category-icon.png
    by-date-background.png
    by-date-icon.png
    by-name-background.png
    by-name-icon.png
    icon-prefs.png

They contain the icons and backgrounds for the different browsing options available on the start page.

###Dynamic image set
The resource directory can also contain two image files for each category displayed when you browse by-category:

    CategoryIcon_Xxx.png
    CategoryBackground_Xxx.png

The Xxx should be the camel-cased version of the category name (i.e. "true crime" becomes "TrueCrime")

As of this writing, the plug-in contains images for the categories Children, Documentary, Series, Entertainment, Movies, News, Sport and Uncategorized - but
you'll probably want to add your own.

###Experimental: series icons
As described in the [Features|Features] section, recordings with the same title will be grouped together as a series, and the series will
be given an icon and a background supplied by MythTV.

But if MythTV does not have any series metadata, the MythRecordings plug-in will as a fallback look use the image files

    unknown-series-background.png
    unknown-series-icon.png

in MythRecordings.bundle/Contents/Resources.

Note that this is experimental (in fact, it is left over from before I realized MythTV could provide series metadata too),
so it'll probably disappear without warning. Use the approach described in [[MythTV series metadata|#MythTV_series_metadata]] instead

##MythTV series metadata

MythTV defines a series as "recordings scheduled by the same recording rule".

Since all recordings are scheduled by a recording rule (a "just this once" recording
is also a recording rule), everything is really a series to MythTV.

But MythRecordings has its own definition of a series ("a group of recordings with the same title"), so we don't care about this 
peculiarity...

###MythTV: adding metadata to a series

Using the MythTV frontend, you can add metadata to a series, as described in 
[[Picking Artwork for Your Recording Rules|http://www.mythtv.org/wiki/Enhancing_Recordings_with_Metadata_Lookup#Picking_Artwork_for_Your_Recording_Rules]]

Where I'm from, there's no established definition of (or tradition for) seasons and 
episodes, and EPG providers don't include that sort of info, so automatic metadata
lookup doesn't work for me - but if you're living in the US, I think it'll work great
for you.

The rest of us will just have to use the manual process in MythTV, until our local
networks get plugged into the 21st century

###MythRecordings: using the series artwork

Once you've got MythTV configured, the rest should work automatically: once MythRecordings
has identified a series, it'll see if any of the recorded episodes have series 
artwork defined - and if so, it will use it.
## More...

If you're a seasoned (or fearless) Python programmer, you can naturally change every detail of this plug-ins behaviour.

If you're not, but you're still comfortable doing minor edits in source code, the [[Programmer customization|Programmer-customization]] 
page will describe a number of further customizations you can make