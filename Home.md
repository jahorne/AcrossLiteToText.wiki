# Welcome to the AcrossLiteToText wiki!

[![XWord Info](https://www.xwordinfo.com/images/XwiSocial2.jpg "XWord Info")](https://www.xwordinfo.com "XWord Info")

## Crossword: Across Lite .puz to text, to XML, and to Json

Since 2007, [XWord Info](https://www.xwordinfo.com/) has been parsing Across Lite .puz files from the New York Times to build up a database of historical and statistical information. It is by far the most complete and most accurate archive of NYT crossword data anywhere (including at the Times!)

This .Net Core console app, written entirely in C#, is a handy command-line utility for anyone dealing with .puz files. More importantly, it demonstrates two essential functions: cracking the binary format of Across Lite, and organizing the resulting data in the correct format for a valid text file. That text file can then be edited, opened in Across Lite, and saved as an updated .puz file.

For details, see [Across Lite to text](https://github.com/jahorne/AcrossLiteToText/wiki/AcrossLite-to-Text)

As of version 2.0, XML files (with richer content) can also be created. Details at [Across Lite to XML](https://github.com/jahorne/AcrossLiteToText/wiki/AcrossLite-to-XML).

Version 2.3 added [Json files](https://github.com/jahorne/AcrossLiteToText/wiki/AcrossLite-to-Json) as well.

## Using the command-line utility

**AcrossLiteToText _from to XmlFilename_**

The first parameter is a file or folder to convert.

The optional second parameter specifies a folder to write the text and XML files into.

A third parameter lets you specify a single XML filename in the "to" folder.

You'll be prompted if parameters are not supplied.

## Some notes on Across Lite

There are some rare Across Lite .puz files that cannot be fully represented by text files alone. Also, Across Lite cannot represent many common crossword elements such as shaded squares, italicized clues, colors, images, etc. It also cannot handle Acrostics or other non-standard forms.

Here's the [official LitSoft documentation](https://www.litsoft.com/across/docs/AcrossTextFormat.pdf) on the Across Lite text format.

There is some [useful documentation here](https://code.google.com/archive/p/puz/wikis/FileFormat.wiki) about the Across Lite binary format. I can't vouch for its accuracy. Logic in the code here is derived from direct examination of the binary files.

## How *you* can help

If you care about crosswords, and you either know or would like to learn C#, this is a great project for you to participate in. Fork your own branch, make your edits, and submit a pull request.

There are some simple and obvious missing features. Notably, the user interface is poor. It would be great to make it friendlier.

Perhaps you're an experienced programmer and can see better ways to accomplish the core features.

Maybe there are new features you think would be great, or you wonder why there isn't better error handling.

Maybe it should optionally output JSON. _Update: Contributor charberg has now added JSON output. Thanks!_

Perhaps you want to go all out and parse encrypted (locked) Across Lite puzzles too. There is information on the web about how to decrypt them.

I'll review your code before it's integrated into the main branch, so be as brave as you like. There's an automatic build that happens on the server each time you submit code, so you'll know right away if you broke the build.

Anything is worth trying or asking about. Contact me via the [XWord Info](https://www.xwordinfo.com "XWord Info") home page link, and tell me your ideas.

## Automated tests

Where are the automated tests? So far, there aren't any. Hey, that's something else you can contribute!

## How to get this handy utility

The binaries are available under Releases, but I encourage you to download and build it yourself. That's my lure to get programmers involved. The utility works fine as is, but over time, I plan to make more XWord Info components open source, and I hope to use this project to build up a community of interested developers.

## The Future

I will update this wiki as questions or ideas come up.

If there is interest, I'll add details for using [Visual Studio or Visual Studio Code](https://visualstudio.microsoft.com/), so you can fork, compile, and run it on your computer. (Separate installation of the [.Net Core runtime](https://dotnet.microsoft.com/download/dotnet-core/3.1 ".Net Core runtime") may be required.)

The rest of the future depends on you.

## Legal Stuff

**PLEASE RESPECT THE COPYRIGHTS ON PUBLISHED CROSSWORDS.**

You need permission from the rights holders for most public and for all commercial uses.

AcrossLiteToText is released under a [GNU General Public License v3.0 license](https://github.com/jahorne/AcrossLiteToText/blob/master/LICENSE). It is free software but there are some limitations.

Jim Horne