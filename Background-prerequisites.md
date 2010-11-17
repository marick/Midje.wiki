Background prerequisites are a way of describing default prerequisites so that you don't have to repeat them. The following description applies to Midje 0.8 and following.

##The short version##

      (fact
         (against-background (f 1) => 2 ...)     ;; as in a #'provided clause
         (function-that-calls-f 2) => 33
         ....)

     (against-background [(f 1) => 2 ...]
         (fact ...)         ;; the background prerequisites optionally apply to each fact.
         (fact ...)
         ....

       (against background (f 1) => 2) ;; applies to the rest of the file.
       (fact ...)

##Details##

Here's a silly little function to illustrate the idea:

    (defn ready
       (and (pilot-ready) (copilot-ready) (flight-engineer-ready)))

If we wanted to pretend we didn't know the order of the tests, [[standard testing theory|http://www.amazon.com/Craft-Software-Testing-Object-Based-Object-Oriented/dp/0131774115]] would tell us we need four tests: one that showed the case where the plane was ready, and three that showed cases it wasn't. Each of the latter three shows which people can override the decision to take off. Using Midje, the tests would look like this:

     (facts
      (ready) => truthy
        (provided (pilot-ready) => true, (copilot-ready) => true, (flight-engineer-ready) => true)
      
      (ready) => falsey
        (provided (pilot-ready) => false, (copilot-ready) => true, (flight-engineer-ready) => true)
      
      (ready) => falsey
        (provided (pilot-ready) => true, (copilot-ready) => false, (flight-engineer-ready) => true)
     
       (ready) => falsey
         (provided (pilot-ready) => true, (copilot-ready) => true, (flight-engineer-ready) => false)))

That's pretty ugly, and all the detail obscures what's special about each fact. Even worse, the `facts` don't check out:

     FAIL for (t_sweet_test.clj:169)
     You claimed the following was needed, but it was never used:
     (copilot-ready)
     FAIL for (t_sweet_test.clj:169)
     You claimed the following was needed, but it was never used:
     (flight-engineer-ready)
     FAIL for (t_sweet_test.clj:172)
     You claimed the following was needed, but it was never used:
     (flight-engineer-ready)

Clojure's `and` is short-circuiting, so it stops evaluating once it sees the first false value. That means the facts really have to be written like this:

     (facts
      (ready) => truthy
        (provided (pilot-ready) => true, (copilot-ready) => true, (flight-engineer-ready) => true)
      
      (ready) => falsey
        (provided (pilot-ready) => false)
      
      (ready) => falsey
        (provided (pilot-ready) => true, (copilot-ready) => false)
     
       (ready) => falsey
         (provided (pilot-ready) => true, (copilot-ready) => true, (flight-engineer-ready) => false)))

Having tests know detail like the order of checks is The Wrong Thing in a large number of cases. Let's rethink.

For any given situation in real life, there's a sort of background of facts that we assume are true unless told otherwise. Because it's a pool of facts that apply in many situations, we're not alarmed if a particular one doesn't apply in some particular situation: assuming a bunch of background facts is different than describing what a particular use of a function needs to make it work.

So in this example, we want to say three kinds of things: what the background assumptions are, what it means when they're true, and what it means if particular ones are violated. One way to write this in Midje is:


        (facts
         (ready) => truthy
     
         (ready) => falsey (provided (pilot-ready) => false)
         (ready) => falsey (provided (copilot-ready) => false)
         (ready) => falsey (provided (flight-engineer-ready) => false))

        (against-background
          (pilot-ready) => true, (copilot-ready) => true, (flight-engineer-ready) => true))

You can place `against-background` statement anywhere you think is clearest. I tend to put it last. The above says "We're normally ready. Here are exceptions that make us unready. Here, by the way, is the background against which exceptions operate."

If you have backgrounds that apply to many `facts`, you can use a wrapper macro. (Note the square brackets.)

      (against-background [(pilot-ready) => true, (copilot-ready) => true, (flight-engineer-ready) => true]
       
        (fact (ready) => truthy
     
        (fact "exceptions"
         (ready) => falsey (provided (pilot-ready) => false)
         (ready) => falsey (provided (copilot-ready) => false)
         (ready) => falsey (provided (flight-engineer-ready) => false))))

You can also set a background that applies to the rest of the file:

        (background
          (pilot-ready) => true, (copilot-ready) => true, (flight-engineer-ready) => true))
        (fact ...)

If you use `clojure.test`, be aware that such a background does **not** apply to tests defined with `deftest`.
