_**Warning:** The concept of series in MythRecordings is experimental, and may change (or go away entirely) without warning._

Because this is an experimental feature, it is switched off by default. Go to the [[Preferences|Customization#channel-settings]] to switch it on.

##MythRecordings and series

The current MythRecordings series concept grew out of a very practical consideration: I've got around a hundred different episodes of "CSI: New York" recorded, and browsing by-title quickly became impractical - it would take minutes to page past "C".

So I decided that when listing by title, everything with the same title would go into a sub-folder - so now listing by title would only have a _single_ entry under "C" (the sub-folder containing all the "CSI: New York" episodes).

This is the history behind the MythRecordings definition of a series: "recordings with the same title are considered episodes of a series of that name". The subtitles would then be used as episode names.

This usually works fine.

###Fixing the title/subtitle mix-up
Unfortunately, it quickly turned out that the titles and subtitles of series were sometimes mixed up.

For instance, episodes 8 of season 14 of the series "CSI" _should_ have title "CSI" and subtitle "Helpless" - instead it's given title "CSI - Helpless" and subtitle "American series from 2014".

The problem is in the EPG data that MythTV receives (see the EPG section below), but it still needs fixing.

The quick fix is to look for "title splitters" such as "-" in the title. If they're found, everything after the splitter is moved to the subtitle.

Using our example from before, 

	Title:    "CSI - Helpless"
	Subtitle: "American series from 2014"

is changed to

	Title:    "CSI"
	Subtitle: "Helpless - American series from 2014"

The set of title splitters is currently "-" and ":".

This is fiddly - sometimes a title actually _should_ include a splitter ("CSI: New York", for instance), so we need to define a set of exceptions too - and I'm not very happy with it, to be honest. See the discussion at the end of this page.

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

In the US, it is my strong impression that this information is filled out correctly and consistently. Outside the US (at least in Europe), this is not the case - meaning that MythTV needs a lot of hand-holding.

##MythTV and series
MythTV recordings are scheduled using _recording rules_.

Everything from a simple "just record this once" to comprehensive "record everything with this title at any time, on any channel - but eliminate duplicates by looking at the subtitle and description" is a recording rule.

I have for instance set a recording rule to record every program with the title "CSI: New York" - which just happens to be a series.

Other people have probably done the same, so in recent versions (since 0.25?), it has been possible to assign a series ID (and _inetref_ in MythTV terms) to a recording rule - see 
[[Picking Artwork for Your Recording Rules|http://www.mythtv.org/wiki/Enhancing_Recordings_with_Metadata_Lookup#Picking_Artwork_for_Your_Recording_Rules]]

MythTV will then retrieve series meta-data - at present only images, it appears - from tmdb or thetvdb.

So the practical MythTV definition of a series is "if a recording rule has an inetref, every recording made using that rule is an episodes of that series".

When a client - such as MythRecordings - retrieves a list of recordings using the MythTV Services API, every recording that is part of a MythTV series is annotated with

- inetref: the inetref of the recording rule that scheduled this recording
- images: any images (fanart) that MythTV has retrieved for this inetref

## Matching the two definitions of a series
Given that MythRecordings and MythTV have different definitions of a series, matching the two takes a little work.

Basically, MythRecordings will use its own definition to group the recordings together in subfolders.

In order to get metadata, however, MythTVs series concept is used as follows: MythRecordings finds the first recording in the subfolder that has series metadata, and then uses that.

##Discussion
Looking back, I'd probably have preferred to just reuse the MythTV series handling, i.e. group everything with the same inetref together - that would avoid the potential mismatches mentioned above.

This being experimental, I'll probably do that any day...