The writer class handles writing to the console and has other useful methods.

<br/><br/>**Settings**<br/>
`bool alternatingColors;` Whether or not to alternate colors.<br/>
`ConsoleColor fgColor0;` Default foreground color.<br/>
`ConsoleColor fgColor1;` Foreground color 1, only used when alternating colors is enabled.<br/>
`ConsoleColor fgWarnColor;`Foreground color to use when a warning is logged.<br/>
`ConsoleColor fgErrorColor;` Foreground color to use when a error is logged.<br/>
`ConsoleColor bgColor;` Default background color to use.<br/>


One way to make use of it is through static usings `using static TastysConsoleUtils.Writer;`
<br/><br/>**Warn**<br/>
This method is used to log warnings to the console and changes the forground and background color, the color changes next time the writer writes to the console.
`Writer.Warn(string message);`<br/>
`Writer.Warn("Something went wrong");`

<br/><br/>**Error**<br/>
Dose something similar to the warn method.<br/>
`Writer.Error(string message);`<br/>
`Writer.Error("Something went terribly wrong");`

<br/><br/>**Clear chunk**<br/>
Clears all the lines from **startheight** to **stopheight** of the console.<br/>
`Writer.ClearChunk(int startHeight, int stopHeight);`<br/>
`Writer.ClearChunk(1, 2);`

<br/><br/>**Write**<br/>
Writes a message to the console with additional options, the message can be timestamped.<br/>
`Writer.Write(object obj, bool timestamp = true);`<br/>
`Writer.Write(obj, true);`

<br/><br/>**WriteLine**<br/>
Dose the same as write but adds a new line.<br/>
`Writer.WriteLine(object obj, bool timestamp = true);`<br/>
`Writer.WriteLine("message", true);`

<br/><br/>**WriteLines**<br/>
`WriteLines(object[] obj, bool timestamp = true);`<br/>
`WriteLines(messages, true);`