One of the things I don't like about Clojure is that syntax or semantic errors are met by "Argh! Loser! Here's 3000 lines of stack trace." Currently, Midje follows in that tradition, but I'd like Midje's parser/translator to respond with something more helpful. 

(This has been a [[pet peeve of mine|http://visibleworkings.com/]] for a long time.)

So: if you make a mistake typing a Midje form, and you had to puzzle to figure out what you did wrong, add the form here, explain what was wrong, and perhaps suggest the error message that would have helped you.

-------------

    (fact (disassemble-folded original => [original])) ; typo
    (fact (disassemble-folded original) => [original]) ; correct

Perhaps some message complaining that an => was observed in an odd place? But will have to take care not to break a zillion of Midje's own tests.