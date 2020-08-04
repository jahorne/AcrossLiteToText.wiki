Contributor **charberg** has added Json output as a new feature. We'll update this page when this arrives in an official release.

All puzzles in a folder are combined into a single Json array. Here's a sample of what it looks like:

```json-object
[{
  "Title":"NY Times, Thu, Jan 30, 2020",
  "Author":"Emily Carroll / Will Shortz",
  "Copyright":"\u00A9 2020, The New York Times",
  "Size":{"Rows":15,"Cols":15},
  "Grid":[
    {"Row":"0COUPLE.GATEWAY"},{"Row":"SUBTLER.ONELOVE"},{"Row":"ARIZONA.1SHOWER"}, ...
  "NotePad":"In the print version of this puzzle, ...",
  "HasCircles":false,
  "IsRebus":{"Codes":"0:IT:I;1:COLD:C;2:COOL:C;3:WARM:W;4:HOT:H;5:ME:M","IsRebus":true}
},
{ ... }
]
```