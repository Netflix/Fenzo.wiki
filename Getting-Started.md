# Getting Binaries

You can find binaries and dependency information at [http://search.maven.org](http://search.maven.org/#search%7Cga%7C1%7Ccom.netflix.fenzo.fenzo-core).

You need Java 7 or later.

# Building

To check out and build Fenzo source, issue the following commands:

    $ git clone https://github.com/Netflix/Fenzo.git
    $ cd Fenzo
    $ ./gradlew build

To do a clean build, issue the following command:

    $ ./gradlew clean build

A clean build will run unit tests, some of which may take several seconds due to testing actions that are based on elapsed time.
