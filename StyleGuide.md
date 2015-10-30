Even though the original code may not have the best (or very consistent) style here are some rules for new or modified code:

* The indentation length is two spaces. No tab characters are allowed. (Two spaces is usually what C mode in Emacs defaults to.) The original code was using tabs heavily and tabs were rendered as three spaces.

* Code blocks after if/for/while/etc statements should always be surrounded by { }, even if it's only one statement.

* Try keeping lines shorter than 80 characters.

* The opening brace for a method/if/for/while/etc should be on the same line, not on its own on the line below.

* Function names should generally be camelCase. Functions that are local to a module (C source file) should start with a lower case character. Functions that are exported and library functions should start with a upper case character.

* Functions that implement a NiKom command should start with "Cmd_". E.g. "Cmd_ChangeUser()".