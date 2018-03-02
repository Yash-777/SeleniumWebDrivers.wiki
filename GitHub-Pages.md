#### [GitHub Pages](https://jekyllrb.com/docs/github-pages/)

[GitHub Pages](https://pages.github.com/) are public web pages for users, organizations, and repositories, that are freely hosted on GitHub’s `github.io` domain or on a custom domain name of your choice. GitHub Pages are powered by Jekyll behind the scenes, so they’re a great way to host your Jekyll-powered website for free.

GitHub Pages is designed to host your personal, organization, or project pages from a GitHub repository.

GitHub Warning Messages :

 * We've detected the file encoding as ISO-8859-1. When you commit changes we will transcode it to UTF-8.
 [Page build failed: File is not properly UTF-8 encoded](https://help.github.com/articles/page-build-failed-file-is-not-properly-utf-8-encoded/)
 * Your site is having problems building: No `/docs` folder was found to build GitHub Pages. Check the source setting for this repository. For more information, see [https://help.github.com/articles/page-build-failed-missing-docs-folder/](https://help.github.com/articles/page-build-failed-missing-docs-folder/).
 
 > ![](https://help.github.com/assets/images/help/pages/missing-docs-folder.png)
 >
 > Source « Your GitHub Pages site is currently being built from the /docs folder in the master branch. Learn more.

Jekyll <sup>[REPOSITORIES](https://github.com/topics/jekyll-theme)</sup>
Jekyll is a blog-aware, site generator written in Ruby. It takes raw text files, runs it through a renderer and produces a publishable static website.

#### [Configuration](https://jekyllrb.com/docs/configuration/)

Jekyll allows you to concoct your sites in any way you can dream up, and it’s thanks to the powerful and flexible configuration options that this is possible. These options can either be specified in a `_config.yml` file placed in your site’s root directory, or can be specified as flags for the jekyll executable in the terminal.

_The `_config.yml` master configuration file contains global configurations and variable definitions that are read once at execution time. Changes made to `_config.yml` during automatic regeneration are not loaded until the next execution._

> Note [Data Files](https://jekyllrb.com/docs/datafiles/) are included and reloaded during automatic regeneration.

Let’s say that you want to add a default layout to all pages and posts in your site. You would add this to your _config.yml file. Place the **`_config.yml`** file in your project’s root directory.

```yml
# File: _config.yml

# Global ConfigurationPermalink
source         : _source
destination    : _deploy

```
* [Themes](https://jekyllrb.com/docs/themes/)
* [Static Files](https://jekyllrb.com/docs/static-files/)





* [Moon](https://github.com/TaylanTatli/Moon) <sup>[Jekyll Theme](https://taylantatli.github.io/Moon/moon-theme/)</sup>
> ![](https://cloud.githubusercontent.com/assets/754514/14509720/61c61058-01d6-11e6-93ab-0918515ecd56.png)

* [Minimal Mistakes Jekyll Theme](https://github.com/Yash-777/minimal-mistakes)

> 
| `air` | `contrast` | `aqua` |
| --- | --- | --- |
| ![air skin](https://mmistakes.github.io/minimal-mistakes/assets/images/air-skin-archive.png) | ![sunrise skin](https://mmistakes.github.io/minimal-mistakes/assets/images/sunrise-skin-archive.png) | ![aqua skin](https://mmistakes.github.io/minimal-mistakes/assets/images/aqua-skin-archive.png) |

* [Merlot theme](https://github.com/Yash-777/merlot)

> ![](https://raw.githubusercontent.com/Yash-777/merlot/master/thumbnail.png)