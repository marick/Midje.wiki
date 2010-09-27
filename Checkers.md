Midje [[Facts]] can have functions on the right-hand side of assertions. Like this:

    (fact (f 33) => even?)

The function is called with the result of the left-hand side. Checkers can also be used to check which arguments apply when trying to match a prerequisite:

    (fact 
      (f 33) => 3
      (provided
         (g even?) => 3))

Here are some predefined functions:

* `(fact (f) =>` **truthy?** 
  
   Use `truthy` when you don't care what particular truth value `f` has, just that it's neither `nil` nor `false`. 

* `(fact (f) =>` **falsey?**

   Use `falsey` when you care that the result is either `nil` or `false`, but don't are which.

* `(fact (f) =>` **(in-any-order [1 2 3])**

   Use `in-any-order` when a `seq` result is to contain a particular set of values, but you don't  care about their order.

* `(provided (f 3`  **anything**) => 3)

   `anything` is usually used for "don't care" arguments in prerequisites but you could also use it to say that you make no assertions about the result of a function.

* `(fact (function-generator 3) =>` **(exactly odd?)**

  Use `exactly` when you want to talk about a particular function and *don't* want that function to act as a checker.

* `fact (explosion) =>` **(throws Exception "boom!")**

  Use `throws` when you expect the function to raise an exception. The `message` argument is optional.
