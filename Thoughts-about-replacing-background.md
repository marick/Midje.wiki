`background` and `against-background` are used for two things: letting you establish [[default prerequisites|Background prerequisites]] that apply to many examples or even facts, and doing [[setup and teardown|Setup, Teardown, and State]] around examples or facts. They've proven too hard to understand and awkward to implement. They need to be replaced.

My idea for replacing `background` is based on these ideas:

1. Setup/teardown is a procedural idea, whereas Midje's dominant metaphor is one of facts, truth statements. A better way to think of setup is to think of telling the runtime: here's a set of facts that I want you to *force* to be true (whereas the prerequisites of `provided` are about simply assuming facts are true).

2. Teardown is not a necessary idea. It's used to undo the state change done by setup. But suppose that you said setup was responsible for getting to the proper state (forcing the proper facts), no matter if the state is the pristine one or one contaminated by a previous test. How hard would that be? I'm suspecting not terribly. (This could leave global state, like a database, dirty - but how often is that actually a problem?)

3. It's useful to think of the setup (or fact-forcing) process as being backward chaining. That is, to establish the prerequisites the `fact` wants, you might need to establish other prerequisites, which might need to establish others, ... As more than one person has observed, Midje has something of a logic programming flavor to it, which is as I intended, and this would extend that metaphor. (I could even imagine using something like core.logic as an execution engine, which raises enticing possibilities I won't get into.)

## Assumed prerequisites


## Forced prerequisites

