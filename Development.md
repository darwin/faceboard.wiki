## Development

Initial clone. Note: You must have ClojureScript environment properly set up on your machine.

    git clone git@github.com:darwin/faceboard.git
    cd faceboard

In a terminal session run figwheel (automatic code rebuilding):

    lein figwheel

In a separate terminal session run garden (automatic css regeneration): 

    lein garden auto

In another terminal session run automatic rebuilding of editor page: 

    lein cljsbuild auto dev-editor

The server should start at [localhost:8000](http://localhost:8000).