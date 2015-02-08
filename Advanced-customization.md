This page describes customizations that require you to edit the source code in 

    MythRecordings.bundle/Contents/Code/__init__.py 

or other files in the plug-in folder (see [[How do I find the Plug-Ins folder?|https://support.plex.tv/hc/en-us/articles/201106098-How-do-I-find-the-Plug-Ins-folder-]])

It doesn't require you to be a seasoned Python programmer, and all you need is a text editor (notepad, gedit,... - don't 
even think of using Word or Write or some other prettifying editor).

But some coding experience is probably needed - and you need to be willing to go through the 
[[channel logs|https://support.plex.tv/hc/en-us/articles/201106148-Channel-Log-Files]].

If you're not comfortable with this, there's still quite a lot of customization you can do - see
[[Customization|Customization]]

###Category aliases

When you browse your recordings by-category, you rely on your schedule provider supplying a
reasonable and consistent set of categories.

But schedule providers are lazy - they get their schedule info from the individual stations,
and they don't try to harmonize the categories.

So you'll end up with lots of essentially synonymous categories ("children", "kids", "børn", "barn", "Childrens entertainment", ...),
fragmenting your category view.

In order to fold all these synonyms intoa single category, the plugin looks in the file

    MythRecordings.bundle/Contents/Resources/CategoryAliases.json

This file contains a list of each group of synonyms (in JSON notation):
	
	[
	   ["SERIES", "Series", "series", "serie"],
	   ["CHILDREN", "Children", "kids"], 
	   ["DOCUMENTARY", "documentary", "educational"], 
	   ["ENTERTAINMENT", "Entertainment", "entertainment"], 
	   ["MOVIES", "Movie", "movie", "film", "Film", "drama", "Drama"], 
	   ["SPORT", "Sport", "sport", "Football", "football", "Fodbold", "fodbold"], 
	   ["UNCATEGORIZED", "Uncategorized", "", "Ukategoriseret"]
	]

Every time the plugin receives a category name from MythTV, it will see if it appears in any of the synonym lists - and if it does, it will be replaced by the first member in the list.

For instance, if MythTV says that a recording belongs to the "Football" category, it will be put in the "SPORT" category.

You can edit this file to manage the categories your schedule provider throws at you.

###Experimental: Title split

As described in [[Experimental: Series, seasons and episodes|Experimental:-Series,-seasons-and-episodes#fixing-the-titlesubtitle-mix-up]], sometimes the schedule providers mangle the title/subtitle of a recording.

To fix this, the plug-in looks in the _title splitters_ list:

    MythRecordings.bundle/Contents/Resources/TitleSplitters.json

This file contains a list (in JSON notation) of the strings needed to split a compound title into it's proper title/subtitle parts:

	[
	   "-", 
	   ":"
	]

All titles are checked for the occurrence of any of these splitters - and if they are found, the title is split into title/subtitle around the first occurrence of the splitter.

For instance the title "Sherlock Holmes: The Hound of the Baskervilles" is split into the title "Sherlock Holmes", and the subtitle "The Hound of the Baskervilles".

You can add to or remove from the list as you want.

For exceptional cases where we _don't_ want the title splitting to take place, we add entries to the file

    MythRecordings.bundle/Contents/Resources/TitleSplitExemptions.json

Titles that match any of the regular expressions in this list are excluded from title splitting

For instance, I record the two series "CSI" and "CSI: New York", and I don't want them to be combined into one (even though there's a ":" in the title).

So I've added the following entry to the title split exemptions file: 

	[
	   "^CSI: New York"
	]

###Adding browse-by subchannels

At the time of this writing, there are 3 main ways of browsing recordings: by-title, by-recording-date and by-category. Changing this requires you to edit the actual python source code in

    MythRecordings.bundle/Contents/Code/__init__.py 

You can add new browse-by methods by adding code snippets like the one for by-category:

    # By category, then by title:
    dir.add
        DirectoryObject
            key=Callback(GroupRecordingsBy, groupByList=['Category', 'Title'], staticBackground=BY_CATEGORY_BACKGROUND),
            title=L2('BY_CATEGORY'),
            thumb=R(BY_CATEGORY_ICON)
        )
    )

In the groupByList, you put the name of the property that each level should be grouped by. In this example, first by Category, then by Title. The property names must be XPATH expressions.

You can also define a (localized) title, an icon and a background image.

Your XPATH expressions will probably not always be as readable as in this example. If so, the XPATH can be translated into a
more readable string using the ReadableKeyNames dictionary:

	ReadableKeyNames = \
	    {
	        "Recording/RecGroup": L2("RECORDING_GROUP"),
	        "Channel/ChannelName": L2("CHANNEL_NAME"),
	        "StartTime": L2("RECORDING_DATE")
	    }