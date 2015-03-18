## Development

Initial clone. Note: You must have ClojureScript environment properly setup on your machine.

    git clone git@github.com:darwin/faceboard.git
    cd faceboard

In terminal run figwheel (automatic code rebuilding):

    lein figwheel

In a separate terminal session run garden (automatic css regeneration): 

    lein garden auto

Server should start at [localhost:3000](http://localhost:3000).