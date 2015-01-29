The MythRecordings plug-in for Plex lets you watch MythTV recordings using Plex.

MythTV is a feature-rich system which not only records TV, but also collects and manages a wealth of information about these recordings: title, descriptions, recording date and status.

Plex is a popular media-server with a multitude of clients for PCs, Macs, mobile phones (both iOS, Android and even Windows Phone) and tablets. It allows viewing video when you're at home near your Plex server, remotely when you're away - and even off-line when you're travelling.

MythRecordings brings these two worlds together: it lets you browse and watch your recordings (using the rich meta-data provided by MythTV) from any of the many Plex clients (giving you all the Plex features you love, including remote and offline viewing)

##Opening the MythRecordings channel
If you have installed the plug-in correctly, you will see this icon in the list of installed channels:

fig

When you open the channel, it will first check that it can connect to your MythTV server. If it can not, you will see this error message:

fig

If this happens, go to the trouble-shooting page

Once you have configured the connection to your MythTV server, the plug-in will offer you a number of different ways to browse you recordings:

fig

All the required information about the recordings is supplied by the MythTV server (which in most cases got it from the EPG provider you configured - but that's a MythTV setup issue)

##Browsing by recording date

This lists all the recordings by recording date, newest first:

fig


##Browsing by title

This lists all the recordings by title, as supplied by MythTV (MythTV originally got it from your EPG-provider, but that's a MythTV issue).

fig

If several recordings with the same title exist, the plug-in will assume that they are episodes of a series, and will group them in a sub-screen:

fig

Opening that sub-screen will list the episodes:

fig

Note: The way series are detected and handled can be configured quite a bit - see the configuration page


##Browsing by category

This will group the recordings according to their category, as supplied by MythTV:

fig

If you select one of the categories, the channel will list all the matching recordings exactly as described in the "By title" section above

Because MythTV receives the category information from the EPG provider (which again probably got it from the individual TV channels), the
categories are often not very consistent - one channel has a category "Children", which is called "Kids" by another and "Kinder" by a third.

If this happens to you, you can clean it up using the settings described on the configuration page


##What you can NOT do with MythRecordings

###Watch live TV.
I know MythTV can do that - but the feature is not available through the MythTV services API, which is the interface MythRecordings uses to soeak with MythTV. Yet, at least - someone may add them some day.


###Schedule recordings
The user interface primitives provided by the Plex platform are just too...primitive for a usable EPG interface. 

Instead, there are many ways to do this that are much better than anything I could achieve: the full MythTV fromtend, the web interface - and my personal favourite: the torc app for iPad (yes, it costs money - a few dollars, I think)


###Delete recordings
This is the one that annoys me the most. Once I've watched a recording, Plex sends me back to the recording screen with the "play" button - this is where I'd like to have a delete button, so I could delete the recording straight away.

But the Plex API doesn't allow you to add buttons to that page.

And I cannot figure out another place where that button would be accessible.

So instead, use the MythTv frontend, the web interface or torc to delete your recordings.


###Track watched/unwatched status
What I mean is: when you have watched an entire recording using MythRecordings, it will still show as "not watched" in MythTV.

This is because that feature is missing in the MythTV services API, and there's no obvious way to implement it in the plug-in