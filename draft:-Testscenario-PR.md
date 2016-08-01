# Summary

### Motivation

The goal of this commit is to, through a group of intertwined changes:

 * **Reduce test boilerplate via project-wide conventions** - define a conventional module-level convenience function that makes single-line, <100 char tests viable without the use of convenience functions that are idiosyncratic to each test module.
 * **Improve readability through greater semantic clarity** - greater semantic clarity about the relation between TestScenario, AtPath, and UCommand without having to read util.rs

### Changes

Updates to individual integration tests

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
    new_ucmd().arg(...).succeeds().stdout_only(...);
}
```

**Example: use new convenience functions for using fixtures as arguments, stdin, or comparison points in tests** (to enable use of main, conventional, single-line approach to beginning tests)

before
```rust
#[test]
fn test_one() {
    let (at, mut ucmd) = testing(UTIL_NAME);
    ucmd.arg(at.read("abc.txt")).succeeds().stdout_only("foobar");
}

#[test]
fn test_two() {
    let (at, mut ucmd) = testing(UTIL_NAME);
    ucmd.pipe_in(at.read("abc.txt")).succeeds().stdout_only("foobar");
}

#[test]
fn test_three() {
    let (at, mut ucmd) = testing(UTIL_NAME);
    ucmd.arg("woof").succeeds().stdout_only(at.read("bark.txt"));
}
```

after
```rust
#[test]
fn test_one() {
    new_ucmd().arg_fixture("abc.txt").succeeds().stdout_only("foobar");
}

#[test]
fn test_two() {
    new_ucmd().pipe_in_fixture("abc.txt").succeeds().stdout_only("foobar");
}

#[test]
fn test_three() {
    new_ucmd().arg("woof").succeeds().stdout_only_fixture("bark.txt");
}
```

**Example: use new semantic struct, function, and instance names for TestScenario**

As a reminder, the main use for binding the TestScenario within the test function is if the test is going to be executing more than one command (including commands that are the utility and those that are not)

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

### Updates to integration test modules

**proposed conventional module-level convenience functions**

In the same way that UTIL_NAME is a module-level convention, these functions build on that avoid each test in the module having to reference both UTIL_NAME and a convenience function.

if you use this function in a module which doesn't have this already defined, you would just copy this function below the ```UTIL_NAME``` declaration. If you can use either this module-level convenience function or the following module-level convenience function, use this one as, besides being more ubiquitous, it removes the need for a ```let```, two bindings, and an equal sign (as well as character length elsewhere).

```rust
fn new_ucmd() -> UCommand {
    TestScenario::new(UTIL_NAME).ucmd()
}
```

Even with the new fixture convenience functions seen above, certain utilities's tests (those which deal with file modification, filesystem attributes reading/modification, etc) will still want an AtPath instance to be available without a lot of boilerplate, and for these functions a conventional module-level convenience function is also available. Just copy and paste under the ```UTIL_NAME``` declaration if needed and not present.

```rust
fn at_and_ucmd() -> (AtPath, UCommand) {
    let ts = TestScenario::new(UTIL_NAME);
    let ucmd = ts.ucmd();
    (ts.fixtures, ucmd)
}
```

### Updates to test/common/util.rs

* ```TestSet``` is now ```TestScenario``` to better reflect its purpose, of setting up a scenario of a default environment with the provided fixtures for which commands will run in. For consistency with other references to instantiating ucmd, its method ```util_cmd``` is now ```ucmd``` and its method ```util_cmd_keepenv``` is now ```ucmd_keepenv```.

* The following fixture convenience functions have been added:

```rust
impl CommandResult {
    ...
    /// like stdout_is(...), but expects the contents of the file at the provided relative path
    pub fn stdout_is_fixture<T: AsRef<OsStr>>(&self, file_rel_path: T) -> Box<&CmdResult> { ... }

    /// like stderr_is(...), but expects the contents of the file at the provided relative path
    pub fn stderr_is_fixture<T: AsRef<OsStr>>(&self, file_rel_path: T) -> Box<&CmdResult> { ... }

    /// like stdout_only(...), but expects the contents of the file at the provided relative path
    pub fn stdout_only_fixture<T: AsRef<OsStr>>(&self, file_rel_path: T) -> Box<&CmdResult> { ... }

    /// like stderr_only(...), but expects the contents of the file at the provided relative path
    pub fn stderr_only_fixture<T: AsRef<OsStr>>(&self, file_rel_path: T) -> Box<&CmdResult> { ... }

    ...
}

impl UCommand {
    ...
    /// like arg(...), but uses the contents of the file at the provided relative path as the argument
    pub fn arg_fixture<S: AsRef<OsStr>>(&mut self, file_rel_path: S) -> Box<&mut UCommand> { ... }

    /// like pipe_in(...), but uses the contents of the file at the provided relative path as the piped in data
    pub fn pipe_in_fixture<S: AsRef<OsStr>>(&mut self, file_rel_path: S) -> Box<&mut UCommand> { ... }
    ...
}
```
* The following obsoleted convenience functions have been removed: ```testing(...)```, ```testset_and_ucommand(...)```

# Addressing likely questions

### How does this make tests shorter if the number of lines in this commit has increased.

This commit results in an average test character length decrease of at least 5% (supporting data below; doesn't count whitespace, doesn't count length of functions the test calls). There are some upfront costs to this change, which amortized over our current tests makes the effective character length across util.rs and all test modules decrease around 2%. But we can expect that number to approach the average test length percentage decrease as we add more tests.

I say "at least" above, because the average test length decrease from this will probably be even more in time. Most current tests use the wordy old assert format (this was not changed as part of this commit), but as we transition to chained format we can expect to see this character difference being a greater percentage of the average test's length.

***supporting data***

running the following

```bash
alias count="sed -r 's/\s//g' | wc -m"
cat tests/test_*.rs tests/common/util.rs | count
```

results in the following for before the commit and after:
before
```
167555 total
```

after
```
164858 total
```

the data about the upfront costs that cause this gap to be only around 2% is extracted from the following:

 * ```cat tests/common/util.rs | count```: difference: ~1500
 * ```grep -ihA2 'fn new_ucmd' tests/*.rs | grep -vi '\-\-' | count```: ~2500
 * ```grep -ihA4 'fn at_and' tests/*.rs | grep -vi '\-\-' | count```: ~2000

In other words the amount of code that was in individual tests has been reduced around 8,700 characters, but this difference has been offset by 6000 upfront costs to add these convenience functions in most of the modules where applicable. This means that on average, new tests that are added will take 5% less characters thanthey would otherwise.

The reason this does not translate into line length is because when modifying existing tests, I made only the changes necessary to use the new format and avoided unnecessary stylistic changes. So for example, most lines of ```let (_, mut ucmd) = testing(UTIL_NAME);``` have been replaced with just ```new_ucmd()``` 
