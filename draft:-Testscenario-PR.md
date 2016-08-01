# Summary

### Motivation

The goal of this commit is two-fold:

 * **Reduce test boilerplate via project-wide conventions** - define a conventional module-level convenience function that makes single-line, <100 char tests viable without the use of convenience functions that are idiosyncratic to each test module.
 * **Improve readability through greater semantic clarity** - greater semantic clarity about the relation between TestScenario, AtPath, and UCommand without having to read util.rs

### Changes

Updates to integration test functions

 * use proposed conventional approach to beginning tests where possible
 * use new convenience functions for using fixtures as arguments, stdin, or comparison points in tests (to enable use of main, conventional, single-line approach to beginning tests)
 * use new semantic struct, function, and instance names for TestScenario

Updates to integration test modules

 * add, as used, the proposed conventional module-level convenience functions

Updates to ```test/common/util.rs```

 * rename TestSet to be more semantically clear - in turn also changing its name and name of its instances in tests.
 * create convenience functions for semantic clarity and proposed conventional fixture approach
 * delete convenience functions obsoleted by proposed conventional method for beginning tests

# Changes

### Updates to integration test functions

**Example: use proposed conventional approach to beginning tests where possible**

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

**Example: use new convenience functions for using fixtures as arguments, stdin, or comparison points in tests** (to enable use of main, conventional, single-line approach to beginning tests)

before
```rust
#[test]
fn test_something() {
    let (at, mut ucmd) = testing(UTIL_NAME)
    ucmd.arg(at.read("abc.txt"))
        .pipe_in(at.read("def.txt"))
        .succeeds()
        .stdout_only(at.read("ghi.txt"));
}
```

after
```rust
#[test]
fn test_something() {
    new_ucmd()
        .arg_fixture("abc.txt")
        .pipe_in_fixture("def.txt")
        .succeeds()
        .stdout_only_fixture("ghi.txt");
}
```

 * use new semantic struct, function, and instance names for TestScenario

before
```rust
#[test]
fn test_something() {
    let ts = TestSet::new(UTIL_NAME);
    ts.util_cmd().arg(...)...
    ...
}
```

after
```rust
#[test]
fn test_something() {
    let scene = TestScenario::new(UTIL_NAME);
    scene.ucmd().arg(...)...
    ...
}
```

#### Minor points

* Most of the savings here are in line length. You will notice the actual line number count has not decreased much by this commit. This is because when modifying existing tests to use TestScenario directly, I made only the changes necessary to use the new format and did not make any stylistic changes.

* For a number of tests which only asserted against stdout (not, for example, asserting an empty stderr, or a success status), the assertion density has not increased by this change. This is because in the new syntax, the decrease from the new ```scene_of``` and ```ucmd``` functions is counterbalanced by using the new chaining syntax (without yet taking full advantage of its assertion density) which it is more agreeable to. When assertions are ultimately added for success code and stderr (by changing ```run()``` to ```succeeds()``` and ```stdout_is(...)``` to ```stdout_only(...)``` there will be a much higher assertion density.