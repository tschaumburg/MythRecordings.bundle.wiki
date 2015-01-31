_**Warning:** The concept of series in MythRecordings is experimental, and may change (or go away entirely) without warning._

Because this is an experimental feature, it is switched off by default. Go to the [[Preferences|Customization#channel-settings]] to switch it on.

##MythRecordings and series

The current MythRecordings series concept grew out of a very practical consideration: I've got around a hundred different episodes of "CSI: New York" recorded, and browsing by-title quickly became impractical - it would take minutes to page past "C".

So I decided that when listing by title, everything with the same title would go into a sub-folder - so now listing by title would only have a _single_ entry under "C" (the sub-folder containing all the "CSI: New York" episodes).

This is the history behind the MythRecordings definition of a series: "recordings with the same title are considered episodes of a series of that name". The subtitles would then be used as episode names.

##The US series/season/episode concept

In the US, there has for decades been a tradition for long-running series, which were divided into _seasons_ (traditionally one per year), each typically consisting of around 26 _episodes_. The history and rationale for this is described in 
[Wikipedia: Series, seasons and episodes|[http://en.wikipedia.org/wiki/Television_program#Seasons.2Fseries]]

Outside the US (and other English speaking countries like the UK and Australia) this series/season/episode concept is much less familiar, although e.g. Netflix and HBO have
introduced it in recent years.

But though the concepts are now known, few non-English series follow the pattern yet. A recent series in Denmark had a sequence of 9 episodes in sprint, 4 episodes in autumn, a couple of Christmas episode and an (early) Easter special the next year. Try fitting that into the season/episode mold...

##Metadata repositories
This concept has over recent years been supported by free online metadata repositories such as [[The Movie Database|https://www.themoviedb.org/]] and [The TV database|http://thetvdb.com/]], which let you retrieve metadata - including multilingual titles, descriptions and various images - about series and their seasons and even individual episodes. If your favourite series - or the newest season or episode - is missing, they even allow you to supply the missing metadata.

These repositories are great for applications like MythTV, Plex - and MythRecordings: if you know the unique identity of a series, you can retrieve artwork, descriptions, ratings, etc.

This unique identity of a series is a number (73696) or a short string ("2458-csi-ny"), depending on the repository. You can find the ID by searching the metadata repository using their web interface - often you'll get multiple hits (thetvdb returns around 70 hits for "CSI New York"), but it's usually easy to resolve for a human.

Often systems like MythTV and Plex will try to identify a series automatically - which is much more difficult, meaning they often need user intervention.

##Electronic Program Guides and the series concept

MythTV fundamentally relies on having advance information about the TV schedules - that's how you schedule recordings. MythTV either gets that from a 3rd party EPG (_Electronic Program Guide_) provider, or embedded in a data channel in your cable or satellite TV signal.

The standards for EPG information (eg. XMLTV) let the EPG provider supply unambiguous series, season and episode identification when a series episode appears in the schedule. This allows MythTV to look up metadata information much more reliably.

In the US, it is my strong impression that this information is filled out correctly and consistently. Outside the US (at least in Europe), this is not the case - meaning that MythTV needs a lot of hand-holding