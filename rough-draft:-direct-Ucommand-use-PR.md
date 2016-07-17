This is the first major pull request of an effort to harmonize integration tests to directly use UCommand with chained assertions, when possible. The advantage of these are as follows

## Advantages over directly using Ucommand WITHOUT chained assertions (individual assert statements)

1. While still available project-wide, chained assertions are more terse and expressive. See the original PR.

## Advantages over indirectly using Ucommand and its asserts through convenience functions

The general problem with using these is that they add a lot to the complexity budget, for an amount of dryness that is can seem almost deceptively than might initially seem. Chaining actually reduces costs in a lot of ways here which are not immediately obvious.

1. Chaining can accommodate any possible utility output scenarios simply. There are eight different possible combinations of (zero/non-zero status code) x (empty/specified stdout stream) x (empty/specified stderr stream), this means defining a function for each, or for some (in which case users have to remember for which) or using Macro (where the user has to remember the possible signatures) or Option (where the tests have to add extraneous None's most of the time)
2. Chaining makes what is being asserted semantically clear. With single functions, either
    1. the user ends up not knowing what stream is being tested against what value, and so they have to dig into the test library to have even a high-level idea of what is being asserted.
    2. you end up compromising most of the brevity advantage because the function names, or args passed in, need to have their names appended (or for the arguments, use OwnTypes) to communicate what is being tested against which stream output. At this point you're essentially doing chaining but without the benefit of the compiler' checking that you did it correctly.
    3. There's some possible ways around this by making a special case for "most common assertion" (like ```assert_success(myExpected, myArgs)``` that is equivalent to ```ucmd().args(myArgs).success().stdout_only(myExpected)```) but that's only a way around it for project developers who have written integration tests. For everyone else it hurts readability because they have no way of knowing on a high level, just reading the test, that ```assert_success``` asserts an empty stderr (or doesn't assert it), and they have to look at the library to confirm what exactly is being tested.
3. When you add these convenience functions it an additional way tests are written because the more complex cases that these functions won't accommodate (reading from a fixture, calling a separate command beforehand etc); this means that people new to the project (both developers and users looking at an individual test) will be really confused because they won't know that brevity is the reason that ```assert_succesful()...``` is used here instead Ucommand.arg (unless a comment is added to each defeating the saved brevity) so they'll be trying to figure out, okay there's something one of these is doing special that I can't immediately understand - in other words even if the convenience functions are very semantically clear, it's still confusing and really only benefits the people writing the tests in the first place.

## Advantages over indirectly using Ucommand and its asserts through module-specific convenience functions

(Currently most convenience methods in use for handling making the call and/or asserting over the results are module specific (e.g. just for chown))

1. When you use test helpers that are project-wide, someone who has not been working on these tests recently, but has recently read any other tests in this project, can come in and instantly be sure of what the test is doing. They don't have to go up to the top of the module to find out or confirm their guesses.
2. Module-specific convenience functions add to the complexity of writing integration tests. Convenience functions that are similar in purpose but written and maintained separately for different modules will or may have different quirks and signatures. This makes it more difficult for contributors to look after multiple integration test modules at once, as they need to keep in their head all the different convenience functions for all of the modules; they have to keep track of their module, their names and signatures. This is still true when, and can even be made worse by, having a convenience function that is copied and pasted to some, but not all, modules.
3. for a lot of convenience functions, it's not D.R.Y. to keep them module-specific. If we are going to use convenience functions like ```expect_successful_stdout()``` we should define it in util.rs and if anything only wrap around it (to pass the utility name) in the modules themselves.

## Advantages over project-wide convenience functions

