*This feature is available in Midje 1.5+.*

On startup, Midje loads `${HOME}/.midje.clj` and `./.midje.clj` (in that order). You can change configuration files with [[lein-midje]]:

```bash
% lein midje :config config-file-1 config-file-2
```

The two given configuration files are used instead of the defaults. They're loaded in left-to-right order. Because `:config` makes Midje forget the default files, you tell it to load no configuration files at all like this:

```bash
% lein midje :config
```

## Changing the configuration

A configuration file is loaded within the `midje.config` namespace. Within it, use `change-defaults` to override Midje's defaults. Here, for example, is how you'd change midje's [[verbosity|print levels]]:

```clojure
(change-defaults :print-level :print-namespaces)
```

If you want Midje to behave differently when run in the repl or via `lein midje`, use `running-in-repl?` 

```clojure
(when (not (running-in-repl?))
  (change-defaults :print-level :print-namespaces))
```

You can temporarily change the configuration like this: 

```clojure
(midje.config/with-augmented-config {:print-level :print-no-summary}
  <forms>...)
```

## Configuration options

* **:print-level** \<keyword>

    Change the verbosity of Midje output. The default argument is `:print-normally`. See [[print levels]] for a list.<p>&nbsp;</p>

* **:emitter** \<namespace name or string>

    The "emitter" formats Midje output. The default emitter is `'midje.emission.plugins.default`. That's currently the only one. You can [[add your own|customizing reporting]], though. If that code is in your project classpath, you can use a namespace name (symbol) to identify it. You can also use a string to refer to a Clojure file that will be loaded with `load-file`. Pqthnames can be absolute or relative to the project root.<p>&nbsp;</p>

* **:check-after-creation** \<true or false>

    By default, Midje facts are checked immediately as they're loaded. When set to `false`, you need to use a [[repl tool|repl tools]] like `check-facts` to check them. Note that [[autotest]] obeys this option.<p>&nbsp;</p>

* **:visible-deprecation** \<true or false>

    By default, Midje warns you (once) when you use a deprecated feature. This option can turn off those warnings.<p>&nbsp;</p>

* **:visible-future** \<true or false>

    By default, Midje produces output for [[future facts]] (TODOs). This option can turn off that output.<p>&nbsp;</p>

* **:partial-prerequisites** \<true or false>

    This option controls what happens when a prerequisite is called with unexpected arguments. Normally, it produces a failure. When this option is set to `true`, though, prerequisites become [[partial|partial prerequisites]], which means that a call with unexpected arguments "falls through" to the true function (if it exists). That's useful for testing recursive functions. Remember that you can scope the behavior 
of prerequisites with `with-augmented-config`. <p>&nbsp;</p>
