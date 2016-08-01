This pull request changes the conventional approach for

 * beginning tests 
 * and using fixtures as arguments, stdin, or comparison points in tests (necessary for additional consistency for beginning tests)

The goal of this commit is two-fold:

 * remove boilerplate needed for each test via convenience functions defined by convention, making it viable to create single-line tests without use of convenience functions that are idiosyncratic to each module.
 * greater semantic clarity about the relation between TestScenario, AtPath, and UCommand without having to read util.rs

## Readability through consistent, intuitive semantics

### Summary

This commit tunes which complexity is hidden, revealing a bit more about ```TestScenario```, and hiding a bit about ```AtPath```, to reflect the most common use cases, and what information is crucial to understanding what's going on behind the scenes.

### Motivation

The goal is to reveal intuitively to readers and writers of tests that all Commands should run and Fixtures will be accessed within a "test scenario" (temporary directory where utility fixtures are copied, and commands run from)

Previously, the ```ucmd``` received from testing was kind of free-floating. A new reader would have no reason to believe it ran in a particular place, or could use relative names, or why. And a test writer would have no way of knowing unless they had read lots of tests or read ```util.rs``` that if they were going to use a command in a test, they should use this thing called ```TestSet```.

Now there is a much less steep, less rocky path (without losing brevity relative to the previous approach) to having a big picture understanding of what's going on in the back end and how to write complex tests.

### Example

Previously, if you had a simple test and a complicated test (which ran two commands in the same directory) you would need very different approaches to implement them.

```rust
#[test]
fn test_my_simple_test() {
    let (at, mut ucmd) = testing(UTIL_NAME);
    ucmd.arg(...).succeeds().stdout_only(at.read("abc.txt"));
}

#[test]
fn test_my_complex_test() {
    let ts = TestingSet::new(UTIL_NAME);
    let at = &ts.fixtures;
    ts.cmd().args(...).run();
    ts.util_cmd().args(...).stdout_only(at.read("abc.txt"));
}
```

Now both simple and complex tests reuse much more of their approach, one which communicates through the type system that commands run relative to a particular text context, and that there can be multiple commands run for the same test context.

```rust
#[test]
fn test_my_simple_test() {
    scene_of(UTIL_NAME).ucmd()
        .arg(...).succeeds().stdout_only_fixture("abc.txt");
}

#[test]
fn test_my_complex_test() {
    let scene = scene_of(UTIL_NAME);
    scene.cmd().args(...).run();
    scene.ucmd().args(...).stdout_only_fixture("abc.txt");
}
```

#### Aside: Avoiding unnecessary declarations of AtPath

Previously, nearly every test either excluded AtPath from a returned tuple, or bound it to a variable that was almost always used to read values that would be passed as an argument or expected as the value of ```stdout``` or ```stderr```

By adding the following convenience functions have been created, this commit avoids the previous situation where each test had to keep track of (or exclude) a separate variable just for the 1% case of using At for another purpose:
* ```arg_fixture```
* ```pipe_in_fixture```
* ```stdout_only_fixture```
* ```stdout_is_fixture```
* ```stderr_only_fixture```
* ```stderr_is_fixture```.

### Brevity

Through the new convenience functions ```scene_of```, ```ucmd()```, ```ucmd_keepenv()```, ```cmd()```, and ```cmd_keepenv```, boilerplate is removed from individual test functions, making the actual content of the test clearer, and making one-liner tests viable. Compare:

before
```rust
let (_, mut ucmd) = testing(UTIL_NAME)
ucmd.arg(...).succeeds().stdout_only(...);
```

after
```rust
scene_of(UTIL_NAME).ucmd()
    .arg(...).succeeds().stdout_only(...);
```

#### Minor points

* Most of the savings here are in line length. You will notice the actual line number count has not decreased much by this commit. This is because when modifying existing tests to use TestScenario directly, I made only the changes necessary to use the new format and did not make any stylistic changes.

* For a number of tests which only asserted against stdout (not, for example, asserting an empty stderr, or a success status), the assertion density has not increased by this change. This is because in the new syntax, the decrease from the new ```scene_of``` and ```ucmd``` functions is counterbalanced by using the new chaining syntax (without yet taking full advantage of its assertion density) which it is more agreeable to. When assertions are ultimately added for success code and stderr (by changing ```run()``` to ```succeeds()``` and ```stdout_is(...)``` to ```stdout_only(...)``` there will be a much higher assertion density.