## Deployment

#### Heroku

First you have [create heroku app](https://devcenter.heroku.com/articles/creating-apps) under your heroku account.

    rake deploy_heroku

#### GitHub Pages

First you have to setup your [gh-pages branch](https://help.github.com/articles/creating-project-pages-manually) and clone it into .build sub-directory. See rakefile's init_build task for inspiration.

    rake deploy_github