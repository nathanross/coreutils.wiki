This is a heavily-opinionated RfC, it contains and proposes convergence around a particular opinion about how to best write longhelps.

# The purpose of this guideline is to ensure a consistent and maximally useful longhelp for users of uutils.

## defaulting to alphabetical ordering of longhelp is philosophically, and effectively, hostile towards the typical end-user and typical use case of the command. It is  hostile to anyone who does not use the command frequently.

The typical *nix utility manual, or longhelp, is, as references go, not designed to help the typical user quickly review related options for a command. It is a reference designed for one purpose: reading other peoples' use of the command. It is optimized, for example, for seeing `cat -E`, wondering what "E" does, then quickly looking it up.

In other words, it is not designed to help people use the command and thus become more familiar with the command, it presumes that the primary use for the help command will be as a decoder ring for the cryptic artifacts of those who, for whatever reason; at some point sat down and studied this list of a dozen and a half options and took notes and/or built a mental map of how they relate.

And this knowledge is reserved for only the most diligent or those who have read it on a whim, as the help message gives no indication of why you would want to know what these flags do. It instead presents you with a several pages long list of options in near-random semantic order and dares you to not read them, betting that you will go ahead and do so on the basis of its reputation itself and a fear of missing out.

## The conventionality of alphabetical ordering is an example of several ways documentation conventions directly compete with the documentation's purpose of informing the end-user.

It offers another, purely ritualistic, benefit of following a convention of ordering options this way. It was also common, for quite a while, to hide many of the details needed to successfully use the program across various different formats (where ```printf --help``` is subtly different than ```man <printf>```, which is itself missing key information found only in ```info <printf>```, and which itself is absent information which can only be found by looking up differently formatted guides, as well as posix coreutils specification). 

Between
* finding and in-depth comparing these various sources (--help, man, info, guide, posix) to see what was missed in the first few
* reading, for utilities with many options, through dozens of semantically disorganized options while trying to track in one's head related options and potential uses of their combinations

 we can look back at a legacy of documentation that, in seeking to have some veneer of standards compliance, often forces the user to spend a couple hours to understand pretty straightforward functions of a utility. Recall that this documentation supposedly exists for the sole purpose of enabling them to understand the functions of this utility. However it is constrained in this duty by a dual loyalty to a secret, additional, purpose of straddling various these documentation conventions.