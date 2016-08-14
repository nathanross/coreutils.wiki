## Cargo script

### Pro: if you have rust, and cargo and cargo script installed, and internet access, no binary hosting is required if you have the CPU and memory and time to build it from source. This also allows cargo to act as a sort of "package manager" doing cargo install for different files

### Con: now you have to think about how to install cargo, which is also a really difficult problem, and probably involves installing dependencies you would not need (beyond cargo itself) than you would need just to run binaries of coreutils that had been shared. 

#### Can't download Cargo. 

the cargo github links to binary hosting but that is NOT official and for a very limited amount of triples. 

#### Can't build Cargo (usually)

Building cargo requires at least cmake, and python and libssl-dev. There are probably lots of coreutils dependencies that were not regarded as worth listing.

#### Even if you could do either, it still restricts you in regard to platforms

Some of the benefits of building and then sharing binaries is that it only needs to be compiled once, and doesn't need to be compiled on the machine it is run on.. Some people have slow computers on which building would be INCREDIBLY cost prohibitive (so much for considering if uutils might make things faster for you), and for others it would be IMPOSSIBLE due to memory constraints, etc.. For these systems, the ONLY way most of its members would ever end up getting coreutils is through binary download.

#### Cargo install actually isn't set up to handle the "installing system-wide binaries" issue, so you end up using cargo script which negates a lot of the benefits of cargo install re. acting as a pseudo "package manager"

## Github releases

## Open source hosting foundations

We'd have to get someone with a lot of experience or at least a really good sense of how to properly go about this. As it will probably be a very slow lead-up and take a lot of time, and will require availability of devs incrmentally.

## Distribution repos

Obviously the best way to get in with the university mirrors, etc, is to piggyback on the good word of a well-mirrored repo. The problem is the ABI difference yet, Debian likes dynamic linking and that's just not sustainable even across weeks in the rust ecosystem with an unstable API right now.