The MythRecordings plug-in for Plex lets you watch MythTV recordings using Plex.

MythTV is a feature-rich system which not only records TV, but also collects and manages a wealth of information about these recordings: title, descriptions, recording date and status.

Plex is a popular media-server with a multitude of clients for PCs, Macs, mobile phones (both iOS, Android and even Windows Phone) and tablets. It allows viewing video when you're at home near your Plex server, remotely when you're away - and even off-line when you're travelling.

MythRecordings brings these two worlds together: it lets you browse and watch your recordings (using the rich meta-data provided by MythTV) from any of the many Plex clients (giving you all the Plex features you love, including remote and offline viewing)

##Opening the MythRecordings channel

Assuming that you have installed the MythRecordings plug-in as described in [[Installation|Installation]], you will see the MythTV icon in the list of installed channels:

[[images/Features/ChannelList.png]]

When you open the channel, you can choose between different ways of browsing you recordings:

[[images/Features/StartPage.png]]

All these are just different ways of organizing the recordings, based on the meta-data managed by MythTV. We'll go through each below

##Browsing by recording date

One of the simplest pieces of meta-data maintained by MythTV is the date and time that a recording was made.

The "By recording date" icon will list all recordings by recording date, newest first:

[[images/Features/ByDate.png]]

All the information you see about recordings - recording date, title, description, even the screenshot from the recording - are provided directly by MythTV.

(Even the "STILL RECORDING" warning derives from MythTV metadata - there are also warnings telling you if the recording missed the start or end of the program)

###Opening a recording
Opening a recording works a little differently on different clients. On most clients, you click or double-click on the recording entry, and you get to the recording screen, where you can click the play button:

[[images/Features/RecordingDetails.png]]

Once you press the "play" button, things should work pretty much like you're used to in Plex (pause, seek forwards/backwards, etc.)

##Browsing by title

MythTV knows the title of every TV programme it has recorded. It gets it either from online programme guides, or by reading schedule data embedded in you digital TV signal - but that's a MythTV subject.

The "By title" icon sorts the recordings alphabetically by this title:

[[images/Features/ByTitle1.png]]

If several recordings have the same title, the plug-in will assume that they are episodes of a series, and will group them together as a single entry:

[[images/Features/ByTitle2.png]]

Notice how some series (eg. "CSI: New York" in the screenshot above) have an image - and sometimes even a description - associated with them, whereas others just have a generic film reel.

The image and description comes from MythTV - see [Configuration: MyhTV series metadata|Configuration#Series_metadata]

Opening a series entry will list the episodes, sorted by recording date:

[[images/Features/ByTitle3.png]]

##Browsing by category

MythTV also collects information about the category - sports, drama, childrens TV, etc. - of each recording.

The "By category" icons sorts the recordings by their category:

[[images/Features/ByCategory1.png]]

If you select one of the categories, the MythRecordings will list all the recordings in that category - by title, exactly as described in the "By title" section above

[[images/Features/ByCategory2.png]]

##What you can NOT do with MythRecordings
There are a number of things that MythRecordings can not do - and we might as well get them out of the way now.

###Watch live TV.
This is by far the most requested feature, but it cannot be done (easily, at least).

I know the MythTV frontend can do that - but the feature is not available through the MythTV services API, which is the interface MythRecordings uses to communicate with MythTV.

MythTV being open source, nothing is stopping a clever programmer from adding live TV to the MythTV Services API. Maybe you could do it? 


###Schedule recordings
The user interface primitives provided by the Plex platform are just too...primitive for a usable EPG interface. And I don't see that changing anytime soon.

Instead, there are many easy and much better ways to schedule recordings: the full MythTV frontend, the web interface - and my personal favourite: the torc app for iPad (yes, it costs money - a few dollars, I think)


###Delete recordings
This is the one that annoys me the most. Once I've watched a recording, Plex sends me back to the recording screen with the "play" button - this is where I'd like to have a delete button, so I could delete the recording straight away.

But the Plex API doesn't allow you to add buttons to that page.

And I cannot figure out another place where that button would be accessible.

So instead, use the MythTv frontend, the web interface or torc to delete your recordings.


###Track watched/unwatched status
What I mean is: when you have watched an entire recording using MythRecordings, it will still show as "not watched" in MythTV.

This is because that feature is missing in the MythTV services API, and there's no obvious way to implement it in the plug-in


### Choose alternative soundtracks or optional subtitles
In countries where DVB TV is transmitted with alternative languages or optional subtitles, users have reported that this extra info is stripped away (at least cannot be selected).

This feature is not used where I live, so I haven't had the opportunity to test it.

But from the error reports it looks like MythTV (or the DVB tuner used) strips away these extra channels.