This pull request changes the default testing approach to be the use of TestSet directly (now called TestScenario) instead of indirectly retrieving an AtPath and Ucommand instance. This offers the following advantages:

### Consistency



### Brevity

Through the new convenience functions ```scene_of```, ```ucmd()```, ```ucmd_keepenv()```, ```cmd()```, and ```cmd_keepenv```, boilerplate is removed from individual test functions, making the actual content of the test clearer. Compare:

before
```rust
let (_, mut ucmd) = testing(UTIL_NAME)
ucmd.arg(...).succeeds().stdout_only(...)
```

after
```rust
scene_of(UTIL_NAME).ucmd()
    .arg(...).succeeds().stdout_only(...)
```

#### Minor points

* Most of the savings here are in line length. You will notice the actual line number count has not decreased much by this commit. This is because when modifying existing tests to use TestScenario directly, I made only the changes necessary to use the new format and did not make any stylistic changes.

* For a number of tests which only asserted against stdout (not, for example, asserting an empty stderr, or a success status), the assertion density has not increased by this change. This is because in the new syntax, the decrease from the new ```scene_of``` and ```ucmd``` functions is counterbalanced by using the new chaining syntax (without yet taking full advantage of its assertion density) which it is more agreeable to. When assertions are ultimately added for success code and stderr (by changing ```run()``` to ```succeeds()``` and ```stdout_is(...)``` to ```stdout_only(...)``` there will be a much higher assertion density.