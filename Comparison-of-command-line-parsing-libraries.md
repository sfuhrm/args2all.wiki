
This is a small comparison of command line parsing libraries in Java.
It is not meant to be complete, but shall help people to find the best
library for their needs.

| Library                                                       | License           | Type  | Liveness | Min JDK |
| ------------------------------------------------------------- |:-----------------:| -----:|----------:|--------:|
| [Args4J](https://github.com/kohsuke/args4j)                   | MIT             | Annotation | Medium (10 months) | 6 |
| [JCommander](https://github.com/cbeust/jcommander)            | Apache 2.0      | Annotation | High (20 days) | 7 |
| [Commons CLI](https://commons.apache.org/proper/commons-cli/) | Apache 2.0      | Builder    | Medium (8 months) | 5 |

### About the columns

* Library: Tells the library name and links to the library development site.
* License: States which software license the library is developed under.
* Type: The API approach this library takes. Annotation means the library uses Java annotations to document the command line options. Builder means the user needs to actively build a command line object model in code.
* Liveness: How much is this library alive? A library that is not changed for a long time is unlikely to receive support or bug fixes.
* Min JDK: The minimum JDK version needed to use this library. If you are forced to use an old JDK, this can be very important.
