Add this to your `.lein/profiles.clj` file: 

```clojure
{:user {:plugins [[lein-midje "3.0-SNAPSHOT"]]}}
```

Then find the temporary directory of your choice and type this:

```bash
% lein new midje quux
```

