This pull request changes the default testing approach to be the use of TestSet directly (now called TestScenario) instead of indirectly retrieving an AtPath and Ucommand instance. This offers the following advantages:

1. Brevity: through the new convenience functions ```scene_of```, ```ucmd()```, ```ucmd_keepenv()```, ```cmd()```, and ```cmd_keepenv```, boilerplate is removed from individual test functions, making the actual content of the test clearer. Compare:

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