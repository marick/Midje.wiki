Were Midje a theorem prover, it could operate with statements like "for all integers *i*, *(f i) < 3*". Since it is but a humble testing framework, it can only work with constants. However, you can make those constants look like variables with *metaconstants*, constant values that are about---or stand in for---a range of constant values. They have a particular notation in Midje:

    (fact (f ...integer...) => #(< % 3))

(You don't actually have to use three dots in metaconstants, just so long as you have at least one on either side.)

Metaconstants play an important role in deferring decisions. Here, for example, is a fact that has to do with historical medical procedures:

    (fact
       (key-dates (procedures)) => {"bleeding" 1738, "cupping" 532}
       (provided
           (procedures) => [...bleeding... ...cupping...]
           (print-name ...bleeding...) => "bleeding"
           (print-name ...cupping...) => "cupping"))

I've put off saying anything about the argument to `key-dates` except that it's a list of *somethings* that can usefully have `print-name` applied to them. I'll be able to code for a long time without committing to any particular data structure for procedures.

It's common for metaconstants to be, essentially, the name of a type (`...procedure...`) and have the prerequisites of facts that mention it be... constraints on?... requirements for?... hints about?... an API for?... that type.