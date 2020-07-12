# Welcome to the AcrossLiteToText wiki!

## Crossword: Across Lite .puz to text file converter

[![XWord Info](https://www.xwordinfo.com/images/logo_451x66.gif "XWord Info")](https://www.xwordinfo.com "XWord Info")

------------

Since 2007, [XWord Info](https://www.xwordinfo.com/) has been parsing Across Lite .puz files from the New York Times, and crunching historical and statistical information about them. It is by far the most complete and most accurate archive of NYT crossword data anywhere (including at the Times!)

This .Net Core console app, written entirely in C#, makes for a handy utility for anyone dealing with .puz files. It also demonstrates two imporant functions, cracking the wacky binary format of Across Lite, and organizing the resulting data in the correct format for a text file. That text file can then be edited and opened in Across Lite, to be saved as an updated .puz file.

Using the features is simple: create a Puzzle object:

`Puzzle puz = new Puzzle(File.ReadAllBytes(file.FullName));`

and then output its Text:

`File.WriteAllLines(textFileName, puz.Text, puz.AnsiEncoding);`

## Some notes on Across Lite

There are some rare Across Lite .puz files that cannot be fully represented by text files alone. For example, some need to be tweaked after the fact by using Shift-8 (asterisk) to add circles. The intention here is that correct text files will be created for every puzzle that *does* have a possible legit text representation, even ones that, say, have some squares with both rebus and circle properties.

Across Lite cannot represent many common crossword elements such as shaded squares, italicized clues, colors, images, etc. It also cannot handle Acrostics or other non-standard forms.

For details on the text file format, see the PDF available from the Help menu in Across Lite.

## How can *you* help

If you care about crosswords, and you either know or would like to learn C#, this is a great project for you to work on.

There are some simple and obvious missing features. Notably, the user interface is poor. It would be great to make it more user friendly.

Your code will be reviewed before it's integrated into the main branch, so be as brave as you like. There's also an automatic build that happens on the server each time you submit code, so we'll know right away if you broke the build.

Perhaps you're an experienced programmer and can see better ways to accomplish the core features. Go ahead and submit a pull request and make me look bad!

Maybe there are new features you think would be great.

Perhaps you want to go all out and handle encrypted (locked) Across Lite puzzles too. There is information on the web about how to do this.

Anything is worth trying or asking about. Contact me via the [XWord Info](https://www.xwordinfo.com "XWord Info") home page link, and tell me your ideas.

## More to come

I will be updating this wiki in the future as questions or ideas come up. In particular, I will try to provide details on setting up the project in Visual Studio Code so you can sync, compile, and run it on your own computer.

Eventually, I expect to publish the binaries as well so you won't have to build the files yourself.

Jim Horne