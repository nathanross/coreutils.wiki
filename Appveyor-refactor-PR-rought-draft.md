Appveyor Refactor for performance and best practices

changes
* defaults to testing via msvc
    * compiles and tests faster
    * the toolchain windows end-users will be more likely to be using
    * superset of errors of mingw testing as mingw provides facades for certain libstd behavior
* separate build-for-release functionality from test functionality ([best practice for separating test and release](http://put-that-link-here))
* uses more recent version of msys2 that is much faster
* because msvc only needs make and not gcc, doesn't download gcc when using msvc, saving time.
