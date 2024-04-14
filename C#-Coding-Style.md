When editing files, keep new code and changes consistent with the style in the files.

1. We use [Allman style](http://en.wikipedia.org/wiki/Indent_style#Allman_style) braces, where each brace begins on a new line. Single line statement block must be enclosed in braces. 
2. We use four spaces of indentation (no tabs).
3. We use `lowerCamelCase` for private fields and use `readonly` where possible. We don't use underscore (`_`) in field names.
4. Avoid more than one empty line at any time. For example, do not have two
   blank lines between members of a type.
5. Avoid spurious free spaces.
   For example avoid `if (someVar == 0)...`, where the dots mark the spurious free spaces.
   Consider enabling "View White Space (Ctrl+E, S)" if using Visual Studio, to aid detection.
6. If a file happens to differ in style from these guidelines, the existing style in that file takes precedence. Fixing style can be done separately and must not carry any functional changes.
7. We only use `var` when it's obvious what the variable type is (i.e. `var stream = new FileStream(...)`, not `var stream = OpenStandardInput()`).