Bundler is used in Jekyll as Ruby gem package manager, where Jekyll itself is one of the gems installed.
It requires a `Gemfile` to define which gems are required for the project, with the related versions.
The versions used are the same [used by GitHub Pages](https://pages.github.com/versions/).
To simplify the process a `jekyll.sh` bash script was added to install all the required tools locally, including Bundler, for which creates a `.bundle` directory in the source tree.