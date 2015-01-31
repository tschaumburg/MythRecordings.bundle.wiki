This page describes customizations that require you to edit the source code in 

    MythRecordings.bundle/Contents/Code/__init__.py 

(see [[How do I find the Plug-Ins folder?|https://support.plex.tv/hc/en-us/articles/201106098-How-do-I-find-the-Plug-Ins-folder-]])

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

The solution is to find the CategoryAliases definition:
	
    CategoryAliases = \
	[
		["SERIES", "Series", "series", "serie"],
		["CHILDREN", "Children", "kids"], 
		["DOCUMENTARY", "documentary", "educational"], 
		["ENTERTAINMENT", "Entertainment", "entertainment"], 
		["MOVIES", "Movie", "movie", "film", "Film", "drama", "Drama"], 
		["SPORT", "Sport", "sport", "Football", "football", "Fodbold", "fodbold"], 
		["UNCATEGORIZED", "Uncategorized", "", "Ukategoriseret"]
	]

The uppercase strings will be passed through localization before being presented to the user.


###Experimental: Title split

Another annoying deficiency in the schedule data is the title/subtitle confusion.

For instance, episodes 8 of season 14 of the series "CSI" should have title "CSI" and subtitle "Helpless"
- instead it's given title "CSI - Helpless" and subtitle "American series from 2014".

This means that eoisodes of CSI will not be grouped together as a series (because they have different titles).

Fixing this is a fiddly, experimental thing - as soon as I come up with something better it'll go away.
But here's how it is now, warts and all:

To fix the title/subtitle mess, I've defined the TITLE_SPLITTERS list:

	TITLE_SPLITTERS = ['-', ':']

If any of these strings appear in a title, it is split there: the first part becomes the title, the second part is added to any existing subtitle.

Using our example from before, 

	Title:    "CSI - Helpless"
	Subtitle: "American series from 2014"

is changed to

	Title:    "CSI"
	Subtitle: "Helpless - American series from 2014"

However, in case there are titles we don't want to split, we add entries to TITLE_NOSPLITTERS:

	TITLE_NOSPLITTERS = ["^CSI: New York"]

Titles that match any of the regular expressions in this list are excluded from title splitting

###Adding browse-by subchannels

At the time of this writing, there are 3 main ways of browsing recordings: by-title, ny-recording-date and by-category.

You can add new browse-by methods by adding code snippets like the one for by-category:

    # By category, then by title:
    dir.add
        DirectoryObject
            key=Callback(GroupRecordingsBy, groupByList=['Category', 'Title'], staticBackground=BY_CATEGORY_BACKGROUND),
            title=L2('BY_CATEGORY'),
            thumb=R(BY_CATEGORY_ICON)
        )
    )

In the groupByList, you put the property that each level should be grouped by. In this example, first by Category, then by Title.
The property names must be XPATH expressions.

You can also define a (localized) title, an icon and a background image.

Your XPATH expressions will probably not always be as readable as in this example. If so, the XPATH can be translated into a
more readable string using the ReadableKeyNames dictionary:

	ReadableKeyNames = \
	    {
	        "Recording/RecGroup": L2("RECORDING_GROUP"),
	        "Channel/ChannelName": L2("CHANNEL_NAME"),
	        "StartTime": L2("RECORDING_DATE")
	    }