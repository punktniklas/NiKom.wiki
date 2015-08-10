Even though the original code may not have the best (or very consistent) style here are some rules for new or modified code:

* The indentation length is two spaces. No tab characters are allowed. (Two spaces is usually what C mode in Emacs defaults to.) The original code was using tabs heavily and tabs were rendered as three spaces.

* Code blocks after if/for/while/etc statements should always be surrounded by { }, even if it's only one statement.

* Try keeping lines shorter than 80 characters.

* The opening brace for a method/if/for/while/etc should be on the same line, not on its own on the line below.