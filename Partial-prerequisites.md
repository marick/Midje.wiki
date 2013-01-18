By default, once you've established a prerequisite for a function, all calls to that function must match a prerequisite. For example, consider this code:

```clojure
(fact 
   (external 8) => "lorem ipsum"
   (provided
     (internal 8) => 11))
```

If `external` calls `internal` with the value `5555`, Midje will report a "You never said `internal` would be needed with these arguments" failure. That's not always what you want. 

Suppose `external` has existed for a long time, and you just want to make it handle a new special case, which will in turn require `internal` to handle its own new special case. Because you're working [[top-down|top down testing]], you want to work on `external` first while using a prerequisite to describe `internal`'s new behavior:

```clojure
(fact "external now works on negative numbers"
   (external -1) => "muspi merol"
   (provided
     (internal -1) => 11))
```

But what if `external` uses `internal` more than once? (Or what if something else `external` calls happens to use `internal`?) To fix that, you'd have to add a prerequisite describing `internal`'s pre-existing behavior. Sometimes doing that makes the fact more clear, but sometimes it's just annoying. 

Therefore: if there's a call to a function, like `internal`, that:

* has at least one prerequisite defined for it, 
* but none of the prerequisites match the arguments in the call,
* and `internal` is already defined as a function, 
* _and_ the configuration variable `midje.config/*allow-default-prerequisites*` (or, after Midje 1.5, the [[configuration option|configuration files]] `:partial-prerequisites`) is set to `true`, then

the existing function will be applied to the given arguments.
