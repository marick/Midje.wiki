In Midje's [[readme|https://github.com/marick/Midje/blob/master/README.md]], I showed this fact:

      (fact
         (numerical-reverser 103) => 301)

One way to implement `numerical-reverser` would be to convert 103 into a string, reverse it, and then parse that string into an integer. String reversal is easy, right?

Well, actually, it doesn't seem to be using the Java functions. My thought process might go like this: "There's no `reverse` function for String?! Wait, there's one on StringBuffer? So I have to move the string into a string buffer, reverse it, then `toString` it? That's crazy. I could change the string into a vector, because that has a Clojure `reverse`, but how do I turn a vector of characters back into a string?... Man, this is not what I want to be thinking about right now."

What I want to do instead of that thinking is what 
Abelson and Sussman dubbed "[[programming by wishful
thinking|http://dsoguy.blogspot.com/2007/01/programming-by-wishful-thinking.html]]" in their masterpiece [[*Structure and
Interpretation of Computer
Programs*|http://groups.csail.mit.edu/mac/classes/6.001/abelson-sussman-lectures/]]. In
that style, while writing `numerical-reverser`, you say to
yourself "I'm going to assume a function 
`string-reverser` exists. That'll make it easy to write `numerical-reverser`."

In Midje, that assumption looks like this:

     (fact 
       (numerical-reverser 103) => 301
       (provided 
          (string-reverser "103") => "301"))

And the code could be written like this:

    (defn numerical-reverser [n]
        (String/parseInt (string-reverser (str n))))

Actually, in Clojure, you can't quite assume `string-reverser`
exists. Because it doesn't, Clojure will complain when you use it
in your definition of `numerical-reverser`. So you have to
predeclare it. I like doing that like this:

     (unfinished string-reverser)

That's the same as `declare`, but it fails more informatively if it's ever called. 

In the object-oriented world, this style is well described in Freeman
and Pryce's [Growing Object-Oriented Software, Guided by
Tests](http://www.growing-object-oriented-software.com/). My original goal for Midje was to repaint that style 
onto the functional landscape, where we can think of test-driven design
as building a web of interrelated facts. 