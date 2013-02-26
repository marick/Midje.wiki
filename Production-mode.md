To prevent Midje forms from being compiled into your code, set `midje.sweet/*include-midje-checks*` to `false`. This is useful if you [[mix facts and source code|mixing facts and source code]].

Midje also obeys clojure.test's `*load-tests*`. 