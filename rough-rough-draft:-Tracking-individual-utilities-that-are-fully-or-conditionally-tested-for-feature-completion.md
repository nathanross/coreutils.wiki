This would probably fit better as a wiki page, but I don't want to presume to create one. So I'm just making an issue for collectively maintaining a list of which utilities so far have integration tests that either fully test for feature completion, or almost do (and what is missing or blocking full testing)

First some definitions, so we can make sure we are all talking about the same thing in this issue. My computer science is not the most extensive, so if anyone has more precise terms I should be using here, please let me know:

**Tested utility** - the utility being testing.

**associated utility** - The GNU Coreutils utility with the same name as the tested utility.

**associated binary** - The binary compiled for that utility from the latest stable version of GNU Coreutils. (For point of reference purposes compiled on a system with the latest stable version of the linux kernel and glibc - for temporary simplicity within this discussion let's assume for this discussion there is a single authoritative binary and system we are testing against)

**blackbox interaction** - Passing inputs to the associated binary within a particular system state and receiving/storing its outputs and apparent changes of system state.

**blackbox model of the associated binary** (just called "Model" from here on out) - A conceptual model of behavior we create that, if implemented, would result in a binary that would be able to repeat that blackbox interaction.

**Utility specification** a specification as to how our utility should function that includes the model and a set of amendments and occlusions to that model determined by the uutils project.

**Our specification includes the model, not the interaction**

To be able to say with certainty that certain code implements part of a specification, one requirement is that that part of the specification is able to be phrased in a decidable way, that could be at least constructively proven.

Without analysis of the associated binary's contents (whether by direct examination or knowledge of the source and the behavior of a compiler that deterministically results in this binary) it is effectively undecidably whether a binary we code and create function the exact same as a GNU coreutils' binary, given the effectively-infinite number of inputs the binary could have. It becomes unmanageable computationally within a half dozen utf-8 code points.

It is, though, decidable for many of the possible blackbox models of that associated binary that particular code implements a particular part of that model. We can't make guarantees to end users that uutils ```printf``` will function the exact same as ```coreutils``` printf; we can guarantee for certain behavior that it will function according to the model (modulo amendments) we provide (informally through documentation), and then leave it to end users to decide if that model is satisfactorily similar to coreutils for the behavior they need.

i.e. we can say "we are stating/demonstrating that the behavior of this utility is to do B for arbitrary A, this is similar to the stated behavior, and undocumented behavior to the extent we are aware, of GNU coreutils"


