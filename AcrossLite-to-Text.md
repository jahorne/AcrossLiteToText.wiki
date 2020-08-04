The Across Lite software lets you convert text files to .puz files. Here's how this software lets you go the other way.

## Some notes on Across Lite

Almost all published crosswords work just fine in Across Lite, but there are some rare .puz files that cannot be fully represented by text files alone. Also, Across Lite cannot represent many common crossword elements such as shaded squares, italicized clues, colors, images, etc. It also cannot handle Acrostics or other non-standard forms.

That caveat aside, converting an Across Lite file to text is easy. You just need the full path to the .puz file:

```c#
Puzzle puz = new Puzzle(File.ReadAllBytes(puzFileName));
```

and then output its Text:

```c#
File.WriteAllLines(textFileName, puz.Text, puz.AnsiEncoding);
```

Here's the [official LitSoft documentation](https://www.litsoft.com/across/docs/AcrossTextFormat.pdf) on the Across Lite text format.