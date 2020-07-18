As of version 2.0, XML files are created along with the standard text files.

Text files have a standard format [defined by LitSoft](https://www.litsoft.com/across/docs/AcrossTextFormat.pdf). You can take the generated text file, open it with Across Lite, and get back the same .puz file you started with.

There is no standard for XML files. (XWord info defines something called XPF. XML files here are similar to but not identical to XPF.) They have advantages over the text files:

1. Their data is structured, and in a common way that any computer language can parse.
1. They contain more information. In particular clues have numbers and answers.
1. There are binary indicators about whether grids have circles or rebus entries.
1. Rebus entries are untangled so complete answer words are shown.

```xml
<Crossword>
  <Title>NY Times, Fri, Jul 13, 2012</Title>
  <Author>Jim Horne and Jeff Chen / Will Shortz</Author>
  <Copyright>© 2012, The New York Times</Copyright>
  <Size>
    <Rows>15</Rows>
    <Cols>15</Cols>
  </Size>
  <Grid>
    <Row>..STIFLEAYAWN..</Row>
    <Row>.NOHOLDSBARRED.</Row>
    <Row>BUSINESSASUSUAL</Row>
    ...
  </Grid>
  <Across>
    <Clue Number="1" Answer="STIFLEAYAWN">Attempt to appear alert, say</Clue>
    <Clue Number="12" Answer="NOHOLDSBARRED">Unregulated</Clue>
    <Clue Number="14" Answer="BUSINESSASUSUAL">The same old, same old</Clue>
    ...
  </Across>
  <Down>
    <Clue Number="1" Answer="SOSAD">"My heart bleeds"</Clue>
    ...
  </Down>
  <HasCircles>false</HasCircles>
  <IsRebus>false</IsRebus>
</Crossword>
```

If HasCircles near the bottom of the file is true, then some of the letters in the Grid will be lower-case, indicating the location of the circles.

If IsRebus is true, the file will also contain one or more RebusCodes that explain how to interpret the rebus keys (usually single-digit integers, unless there are more than 10.)

```xml
  <IsRebus>true</IsRebus>
  <RebusCodes>
    <RebusCode>0:WINTER:W;</RebusCode>
    <RebusCode>1:SPRING:S;</RebusCode>
    <RebusCode>2:SUMMER:S;</RebusCode>
    <RebusCode>3:FALL:F;</RebusCode>
  </RebusCodes>
```

The last letter in the RebusCode is a single character that Across Lite will accept as correct if you don't bother to enter the entire rebus string.