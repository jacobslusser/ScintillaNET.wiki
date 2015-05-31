# Increase Line Spacing

Feeling like your text is a little too cramped? Having a little extra space between lines can sometimes help the readability of code. In some text editors and IDEs you would need to use a different font which has a larger ascent and/or descent (I'm looking at you Visual Studio). In Scintilla you can increase the text ascent and decent independently of the font using the `ExtraAscent` and `ExtraDescent` properties.

```cs
// Increase line spacing
scintilla.ExtraAscent = 5;
scintilla.ExtraDescent = 5;
```
