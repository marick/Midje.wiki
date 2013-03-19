Midje 1.6 is currently being developed. See [the main page](http://github.com/marick/Midje) for the most recent version number.

* **autotest can take file arguments** (Joseph Wilk)

    The `:dirs` option is deprecated, replaced by `:files` or `:file`. The arguments
    can be files or directories.

    ```clojure
    (autotest :file "test/midje/t_repl.clj")
    (autotest :files "test/midje/t_repl.clj" "src/midje")
    ```