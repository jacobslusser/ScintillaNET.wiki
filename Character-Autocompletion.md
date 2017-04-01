This page will demonstrate the implementation of how to autocomplete `() {} [] '' ""`. It is easily achievable using the `CharAdded` event, which is triggered whenever a character is inserted.

The simplest and most basic way of doing it:
```c#
private void scintilla_CharAdded(object sender, CharAddedEventArgs e)
{
    switch (e.Char)
    {
        case '(':
            scintilla.InsertText(scintilla.CurrentPosition, ")");
            break;
        case '{':
            scintilla.InsertText(scintilla.CurrentPosition, "}");
            break;
        case '[':
            scintilla.InsertText(scintilla.CurrentPosition, "]");
            break;
        case '"':
            scintilla.InsertText(scintilla.CurrentPosition, "\"");
            break;
        case '\'':
            scintilla.InsertText(scintilla.CurrentPosition, "'");
            break;
    }
}
```

That is basically it. As simple as it gets. However, the code above is perhaps great only if you do not intend to autocomplete `'' and ""`. The reason is that `'' and ""` will embarrassingly always autocomplete no matter where they are inserted. For example, let say you are going to write "you're" while have `''` autocompletion enabled. Your output will be "you''re". Oops! You sure don't want that, do you? This is why the code above needs to be developed further to become smarter.

Let's start with the variables we're going to declare:
```c#
// int; the current position of caret
var caretPos = scintilla.CurrentPosition;

// bool; the caret is at the very beginning of the document
var docStart = caretPos == 1;

// bool; the caret is at the very end of the document
var docEnd = caretPos == scintilla.Text.Length;
```
```c#
// int; gets what's before the inserted character. Notice the ternary operator.
// If the caret is at the beginning of the document, Scintilla will not check
// what's behind it (because there's nothing)
var charPrev = docStart ? scintilla.GetCharAt(caretPos) : scintilla.GetCharAt(caretPos - 2);

// int; gets what's after the inserted character
var charNext = scintilla.GetCharAt(caretPos);
```
```c#
// bool; checks if what's behind the inserted character is a space, tab,
// new line, or a carriage return. They are "flags" that will be used to
// allow the autocompletion of the '' or ""
var isCharPrevBlank = charPrev == ' '  || charPrev == '\t' || charPrev == '\n' || charPrev == '\r';

// bool; same as above, but for what's after the inserted character.
// docEnd will allow the autocompletion after the caret has reached
// the end of the document
var isCharNextBlank = charNext == ' '  || charNext == '\t' || charNext == '\n' || charNext == '\r' || docEnd;
```
```c#
// bool; checks if the inserted character is enclosed. ie: ['']
var isEnclosed = (charPrev == '(' && charNext == ')') ||
                 (charPrev == '{' && charNext == '}') ||
                 (charPrev == '[' && charNext == ']');

// bool; checks if the inserted character is enclosed, but there's a
// space before or after it. ie: ['' ][ '']
var isSpaceEnclosed = (charPrev == '(' && isCharNextBlank) || (isCharPrevBlank && charNext == ')') ||
                      (charPrev == '{' && isCharNextBlank) || (isCharPrevBlank && charNext == '}') ||
                      (charPrev == '[' && isCharNextBlank) || (isCharPrevBlank && charNext == ']');
```
```c#
// bool; combination of all of the variables above
var isCharOrString  = (isCharPrevBlank && isCharNextBlank) || isEnclosed || isSpaceEnclosed;
```

And now, the switch statement:
```c#
switch (e.Char)
{
    case '"':
        /* Improve the behavior of the autocompletion so that the caret
         * does not remain in the center upon multiple character insertions
         * This is how it will work:
         * 
         * | is a caret line.
         * => is output
         * 
         * insert ' => '|'
         * insert ' again => ''|
         * insert ' again => '''|
         * and so on...
         *
         * This is the same behavior observed in VS Code, Sublime Text and
         * Notepad++.
        */
        if (charPrev == 0x22 && charNext == 0x22)
        {
            scintilla.DeleteRange(caretPos, 1);
            scintilla.GotoPosition(caretPos);
            return;
        }
        // Make sure all the flags apply
        if (isCharOrString)
            scintilla.InsertText(scintilla.CurrentPosition, "\"");
        break;
}
```

Finally, let's put all of the above in a method to keep the `CharAdded` event clean and tidy.
```c#
private void InsertMatchedChars(CharAddedEventArgs e)
{
    var caretPos = scintilla.CurrentPosition;
    var docStart = caretPos == 1;
    var docEnd   = caretPos == scintilla.Text.Length;

    var charPrev = docStart ? scintilla.GetCharAt(caretPos) : scintilla.GetCharAt(caretPos - 2);
    var charNext = scintilla.GetCharAt(caretPos);

    var isCharPrevBlank = charPrev == ' '  || charPrev == '\t' ||
                          charPrev == '\n' || charPrev == '\r';

    var isCharNextBlank = charNext == ' '  || charNext == '\t' ||
                          charNext == '\n' || charNext == '\r' ||
                          docEnd;

    var isEnclosed      = (charPrev == '(' && charNext == ')') ||
                          (charPrev == '{' && charNext == '}') ||
                          (charPrev == '[' && charNext == ']');


    var isSpaceEnclosed = (charPrev == '(' && isCharNextBlank) || (isCharPrevBlank && charNext == ')') ||
                          (charPrev == '{' && isCharNextBlank) || (isCharPrevBlank && charNext == '}') ||
                          (charPrev == '[' && isCharNextBlank) || (isCharPrevBlank && charNext == ']');

    var isCharOrString  = (isCharPrevBlank && isCharNextBlank) || isEnclosed || isSpaceEnclosed;

    switch (e.Char)
    {
        case '(':
            scintilla.InsertText(scintilla.CurrentPosition, ")");
            break;
        case '{':
            scintilla.InsertText(scintilla.CurrentPosition, "}");
            break;
        case '[':
            scintilla.InsertText(scintilla.CurrentPosition, "]");
            break;
        case '"':
            // 0x22 = "
            if (charPrev == 0x22 && charNext == 0x22)
            {
                scintilla.DeleteRange(caretPos, 1);
                scintilla.GotoPosition(caretPos);
                return;
            }

            if (isCharOrString)
                scintilla.InsertText(scintilla.CurrentPosition, "\"");
            break;
        case '\'':
            // 0x27 = '
            if (charPrev == 0x27 && charNext == 0x27)
            {
                scintilla.DeleteRange(caretPos, 1);
                scintilla.GotoPosition(caretPos);
                return;
            }

            if (isCharOrString)
                scintilla.InsertText(scintilla.CurrentPosition, "'");
            break;
    }
}
```
```c#
private void scintilla_CharAdded(object sender, CharAddedEventArgs e)
{
    InsertMatchedChars(e);
}
```

That all, folks! `'' and ""` are now much smarter and will not trigger between text.