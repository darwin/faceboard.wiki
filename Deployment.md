## Deployment

#### GitHub Pages

First you have to setup your [gh-pages branch](https://help.github.com/articles/creating-project-pages-manually) and clone it into `.build` sub-directory of the faceboard project. See rakefile's [init_build task](https://github.com/darwin/faceboard/blob/23e71e17eaddb919dc15a19379ef2447fb8ef669/rakefile#L106-L110) for inspiration.

Then execute and the app should get built into `.build` and committed and pushed to gh-pages:

    rake deploy

Note: you might want to update [some settings](https://github.com/darwin/faceboard/blob/23e71e17eaddb919dc15a19379ef2447fb8ef669/rakefile#L87-L90) passed into app's environment.

