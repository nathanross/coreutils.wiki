This is the first major pull request of an effort to harmonize integration tests to directly use UCommand with chained assertions, when possible. The advantage of these are as follows

## Advantages over directly using Ucommand WITHOUT chained assertions (individual assert statements)

1. While still available project-wide, chained assertions are more terse and expressive. See the original PR.

## Advantages over module-specific convenience functions

(Currently most convenience methods in use for handling making the call and/or asserting over the results are module specific (e.g. just for chown))

1. When you use test helpers that are project-wide, someone who has not been working on these tests recently, but has recently read any other tests in this project, can come in and instantly be sure of what the test is doing. They don't have to go up to the top of the module to find out or confirm their guesses.
2. Module-specific convenience functions add to the complexity of writing integration tests. Convenience functions that are similar in purpose but written and maintained separately for different modules will or may have different quirks and signatures. This makes it more difficult for contributors to look after multiple integration test modules at once, as they need to keep in their head all the different convenience functions for all of the modules; they have to keep track of their module, their names and signatures. This is still true when, and can even be made worse by, having a convenience function that is copied and pasted to some, but not all, modules.
3. for a lot of convenience functions, it's not D.R.Y. to keep them module-specific. If we are going to use convenience functions like ```expect_successful_stdout()``` we should define it in util.rs and if anything only wrap around it (to pass the utility name) in the modules themselves.

## Advantages over project-wide convenience functions

