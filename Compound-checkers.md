If you want to make more than one check per [[checker|Checkers]], one option is to write a [[chatty checker|Chatty Checkers]]. If that doesn't work for you, this idiom works well:

     (defmacro finds [expected]
       `(fn [actual#]
           (and (expect actual# => ~expected)
                   (expect @count-atom => (count ~expected)))
        true))

For an explanation and other alternatives, see [[the compound-checkers example|https://github.com/marick/Midje/blob/master/examples/sweet-examples/compound-checkers/src/compound/two_finder.clj]]. 

If you need something still more complicated,you might find [[line numbers in helper functions]] useful.
