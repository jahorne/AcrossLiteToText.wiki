Contributor **charberg** has added Json output as a new feature in version 2.3. Here's how to create the Json file:

```c#
// Create the puz object as before. Then:

Crossword crossword = puz.CrosswordObject;
string json = JsonSerializer.Serialize(crossword);
File.WriteAllText(jsonPath, json);
```

As with XML, there is no standard Json representation for crosswords, but this format makes parsing easy. When a single .puz file is converted, it looks like this:

```js
{
  "Title":"NY Times, Thu, Jan 30, 2020",
  "Author":"Emily Carroll / Will Shortz",
  "Copyright":"\u00A9 2020, The New York Times",
  "Size":{"Rows":15,"Cols":15},
  "Grid":[
    {"Row":"0COUPLE.GATEWAY"},{"Row":"SUBTLER.ONELOVE"},{"Row":"ARIZONA.1SHOWER"}, ...
  "NotePad":"In the print version of this puzzle, ...",
  "HasCircles":false,
  "IsRebus":{"Codes":"0:IT:I;1:COLD:C;2:COOL:C;3:WARM:W;4:HOT:H;5:ME:M","IsRebus":true}
}
```

When multiple .puz files are processed, they are all combined into a single file, similar to how XML works. In the JSON case, the file is an array of objects like this:

```js
[{
  "Title":"NY Times, Sun, Jul 19, 2020 DOUBLES PLAY",
  "Author":"Wyna Liu / Will Shortz",
  "Copyright":"2020, The New York Times",
  "Size":{"Rows":21,"Cols":21},
  "Grid":[{"Row": "..."
  ...
},
{
  ...
}]
```

Json (JavaScript Object Notation) can be used in many languages (including C#) but JavaScript makes it simple:

```js
var obj = JSON.parse(theData);
```