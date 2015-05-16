## Prerequisite

You must have ClojureScript environment properly set up on your machine.

My machine:

    > java -version
    java version "1.8.0_25"
    Java(TM) SE Runtime Environment (build 1.8.0_25-b17)
    Java HotSpot(TM) 64-Bit Server VM (build 25.25-b02, mixed mode)

    > lein --version
    Leiningen 2.5.1 on Java 1.8.0_25 Java HotSpot(TM) 64-Bit Server VM

## Development

Initial clone.

    git clone git@github.com:darwin/faceboard.git
    cd faceboard

In a terminal session run figwheel (automatic code rebuilding):

    lein figwheel

In a separate terminal session run garden (automatic css regeneration): 

    lein garden auto

In another terminal session run automatic rebuilding of editor page: 

    lein cljsbuild auto dev-editor

The server should start at [localhost:8000](http://localhost:8000).