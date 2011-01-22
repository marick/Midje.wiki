When designing, one of the things you have to decide is what to put off until later. The exact "shape" of the data is often a good thing to put off. Clojure helps you with that. You can decide you need to access elements of a collection in first-to-last order without having to settle on whether that collection is a list, a vector, or a lazy sequence. You can decide to write `(:key thing)` without deciding whether the `thing` is a map or a record. 

More generally, you can invent the functions you need and worry later about which organization of data makes those functions easy to write and run fast enough (possibly tweaking your early decisions when "later" comes). We've known about this style of design for [a zillion years](http://en.wikipedia.org/wiki/Abstract_data_type). Why bring it up now?

It's because things break down when it comes to tests. Tests require real data---constant, completely defined values for the code to operate on. That can force you to make decisions earlier than you might like. And, especially as the data gets complicated (maps of sequences of maps...), tests take longer to write and update.

**Metaconstants** help with that problem. They let you say to the test "this symbol here---it *stands in for* the constant data you'd otherwise expect. Instead of calling actual functions on that data, I'll tell you what those functions would have returned if they'd been called for real. Use those values." 

As an example, suppose I were working on a program to decide for me what movie to watch this weekend. Some of my program's rating should depend on those of my favorite critics, but I also want to bump the rating up a bit if the movie has one of my favorite actors in it. Here's a test:

```clojure
     (fact
       (my-rating ...movie...) => (roughly (* 3 1.2))
       (provided
         (critical-rating ...movie...) => 3
         (has-favorite-actor? ...movie...) => truthy))
```

Here, `...movie...` is a metaconstant. The only way the test restricts the real data is to declare that `critical-rating` and `has-favorite-actor?` must apply to it. You could use anything as a standin---in Ruby, I use strings---but I like the way the metaconstants stand out.

The only special property of metaconstants is that Midje will define them for you when it sees them in your test. You don't need to write something like this before the test:

```clojure
     (def ...movie... "...movie...")
```

Midje considers any symbol beginning and ending with a period as a metaconstant. So if three dots are too garish for you, use can use one or two.
