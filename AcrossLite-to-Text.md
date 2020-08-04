Converting an Across Lite file to text is easy. You just need the full path to the .puz file:

```c#
Puzzle puz = new Puzzle(File.ReadAllBytes(puzFileName));
```

and then output its Text:

```c#
File.WriteAllLines(textFileName, puz.Text, puz.AnsiEncoding);
```