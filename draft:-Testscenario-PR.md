# Summary

### Motivation

The goal of this commit is two-fold:

 * **Reduce test boilerplate via project-wide conventions** - define a conventional module-level convenience function that makes single-line, <100 char tests viable without the use of convenience functions that are idiosyncratic to each test module.
 * **Improve readability through greater semantic clarity** - greater semantic clarity about the relation between TestScenario, AtPath, and UCommand without having to read util.rs

### Changes

This pull request changes the conventional approach within different testcases for

 * beginning tests 
 * and using fixtures as arguments, stdin, or comparison points in tests (necessary for additional consistency for beginning tests)

the pull request also updates ```test/common/util.rs``` to

 * rename TestSet to be more semantically clear - in turn also changing its name and name of its instances in tests.
 * create convenience functions for semantic clarity and proposed conventional fixture approach
 * delete convenience functions obsoleted by proposed conventional method for beginning tests

# Details

### Reduce test boilerplate via project-wide conventions

Through the new conventional function ```new_ucmd()```, which can be called without use of a declaration, boilerplate can be removed across individual test cases. 

before
```rust
#[test]
fn test_something() {
    let (_, mut ucmd) = testing(UTIL_NAME)
    ucmd.arg(...).succeeds().stdout_only(...);
}
```

after
```rust
#[test]
fn test_something() {
    new_ucmd()
        .arg(...).succeeds().stdout_only(...);
}
```

#### Minor points

* Most of the savings here are in line length. You will notice the actual line number count has not decreased much by this commit. This is because when modifying existing tests to use TestScenario directly, I made only the changes necessary to use the new format and did not make any stylistic changes.

* For a number of tests which only asserted against stdout (not, for example, asserting an empty stderr, or a success status), the assertion density has not increased by this change. This is because in the new syntax, the decrease from the new ```scene_of``` and ```ucmd``` functions is counterbalanced by using the new chaining syntax (without yet taking full advantage of its assertion density) which it is more agreeable to. When assertions are ultimately added for success code and stderr (by changing ```run()``` to ```succeeds()``` and ```stdout_is(...)``` to ```stdout_only(...)``` there will be a much higher assertion density.