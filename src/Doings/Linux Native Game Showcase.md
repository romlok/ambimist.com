## Linux Native Game Showcase

![Video thumbnail for one of the showcases](/img/lngs/showcase_thumb.jpeg)

Since the start of September 2026, I've been compiling weekly showcases of native-Linux games that release on Steam, and uploading the videos to my [Game Gubbins PeerTube channel](https://spectra.video/c/game_gubbins/videos).  (Though since their relevance is short-lived, I only keep the most recent few showcases to avoid cluttering up my channel, and to save my PeerTube provider some resources)

Each showcase is a compilation of the first trailer video on each game's Steam page, capped at 1 minute per trailer.  These videos, plus some custom bumper/title cards, are all fed into one enormous ffmpeg command to produce the finished showcase.

To try and avoid embedding my own genre and stylistic biases, there's no explicit curation beyond some general inclusion criteria.


### Inclusion criteria

The numbers vary week to week, but even for only games supporting Linux natively, there are a *lot* of new releases every week.  So I've defined a few criteria to filter out some of the noise:


#### Must advertise Linux support

This should be more or less obvious - the game's store page has to have the SteamOS icon indicating Linux is supported natively.


#### Must have a non-empty Linux depot

A disappointing number of games which purport to support Linux natively don't actually support Linux natively, or are victims of Steam's convoluted and confusing system and its admin UI.

In Steam, a "depot" is a container for some or all of a game's files.  These can be tagged as specific to one or more operating systems, so different OSes can receive different files for the same game.

Thus I only include games that:

1. Have at least one Linux-specific depot *which is not empty*; or
2. Have zero OS-specific depots - ie. every OS gets all the files.


#### Must have a Linux launch config

Delivering the files is only one of the necessary steps for having a game run from Steam.  You also have to have at least one launch option pointing to the Linux binary.

The intended way of doing this in Steam's back-end is to provide a launch config for each OS/platform, pointing to a native executable.  Though I have seen one game which for some reason just gave all the launch options to everyone, forcing the end user to pick the right one for their platform!

Some developers also seem to think that pointing Linux users at a Windows exe file is all you need to do, so for showcase purposes any config pointing to an executable that ends in .exe is considered invalid!


#### No AI

No slop.  This is an ethical stance.

Unfortunately, Steam is kinda wishy-washy on their AI disclaimers.  Not only does Steam not consider vibe coding to warrant a disclaimer, but as far as I can tell there's no punishment for lying or "forgetting" to mention this information.

It would be far better if developers were given an option to explicitly attest that no GenAI has been used, in a standardised form, but I have to do my best with the information Steam provides.


#### The trailer must have audio

This is a fairly new addition to the inclusion criteria, but for a video showcase, it's an attempt to raise the quality bar a little.


#### Full releases, not Early Access

This is a criteria I've wavered back and forth on.  As a rule, I don't personally purchase Early Access games - I'd rather wait for the experience to be complete (or cancelled, or abandoned and just shat out) before I judge it - but I don't take a particularly hard stance, and do think it can be valuable to give Early Access games exposure.

But I most recently started excluding Early Access games after a couple of weeks of 2+ hour showcases, where I was looking for any lever I could find to cut down the runtime!


### Why do I do this?

I'm doing this because I'm a Linux user who likes to play games, and who wants to support artists who choose to explicitly support Linux with their games.

I'm also a Fedizen, and want to promote using platforms outside the mainstream tech companies' walled gardens, including PeerTube for hosting videos.

And as a consequence of reviewing each showcase before uploading it (just in case something untoward gets in!), I find it's become a major source for my finding interesting new games!


### Interested?

Check out the previous showcases on my [Game Gubbins PeerTube channel](https://spectra.video/c/game_gubbins/videos), and subscribe with your Fediverse account or plain RSS to get updated on new showcases every weekend!
