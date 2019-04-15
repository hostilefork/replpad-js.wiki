## WATCH Dialect

The WATCH dialect is based on [experiments in "Ren Garden"](https://youtu.be/0exDvv5WEv4?t=474), which was a Qt-based Rebol project circa 2015.  Features are being added to ReplPad-JS as they become technically feasible.

Evaluations of the watchlist happen each time the user is returned to the console prompt.  So the watches are not updated while code is running.  The code must complete, be canceled, or execution must stop at a breakpoint.

*(Note: Cancellation and breakpoints are currently under construction in libRebol.js; running under the browser's rules presents new challenges for these features.  See ["On Giving libRebol.js More Powers than JavaScript"](https://forum.rebol.info/t/on-giving-librebol-js-more-powers-than-javascript/849) for some background reading.)*

### /ON, /OFF

These are instructions to show and hide the watch window.  While the window is hidden, no evaluations will be run.

Any watch instruction will implicitly show the watch window if it is not shown already.

The reason that PATH!s are used to signal instructions vs. WORD!s is that `watch on` would have a different meaning, of watching the variable contained in the word ON.  A PATH! with a leading slash is easy to type (no shift-key).

*(Question: Should showing and hiding the window be different from enabling and disabling watches?  How might terms like /SHOW or /ENABLE or /DISABLE come into play?)*

### WORD!

Watching a WORD! will watch the value of that word with that specific binding.

### To be continued...

(There's only one of the Ren Garden features implemented right now.  This page is a placeholder, so there's something to put in the link for the HELP on WATCH.)