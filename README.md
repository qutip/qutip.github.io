Repository for QuTiP web pages
------------------------------

This repository contains the Jekyll source documents for building the
QuTiP and family packages website at [https://qutip.org](https://qutip.org).

Writing a Blog Post
-------------------

To add a posting to the [news](https://qutip.org/news) website you add a new file to the `_posts` folder.
There are already other files you can take inspiration from or you can [read the full documentation](https://jekyllrb.com/docs/step-by-step/08-blogging/) provided by Jekyll.

A few things to keep in mind:

- Make sure the file name is in `YYYY-MM-DD-filename.md` format, where `filename` can be of your choosing but unique.
- The `title` attribute at the top of the page will be the main header of the post and shows up on the overview page and homepage.
- The first paragraph of your post will be shown on the overview page. It is advisable to put important links or a (very) short and catchy introduction there.
- Using the `readmore` attribute, you can decide if your post should get its own page (set to `readmore: True`) or not (`readmore: False`).
See the difference of [this](https://qutip.org/news#new-website) and [this](https://qutip.org/news#qutip5-release) post.
- Assets like images are managed in the `assets` (*not* `images`) folder.

Announcing a New Release
------------------------

When a new version of qutip is released, the website needs to be updated as well.
This comes in three simple steps:

1. Update the corresponding links and version numbers in `_data/release_info.yaml`
2. In `documentation.md`, move the (now) old entry to the **Previous releases** section and create a new one in the **Latest releases** one
3. Update `download.md` in the same way

Finally, check that the HTML and Markdown structure is correct and validate your results by testing it locally.

Adding a New Package to Ecosystem Page
--------------------------------------

A package must be published on PyPI, be well maintained, and build on QuTiP's core functionality (such as `Qobj` and solvers) to be added on our _[QuTiP Ecosystem](https://qutip.org/packages)_ page. To add a new Python package you only need to edit `_data/packages.yaml` file by adding the following details of your package:

```
- name:
  domain:
  description:
  pypi:
  github:
  organization:
  dependency:
  qutipRole:
  license:
```

Only the organization name is optional. In case your package doesn't belong to any of the existing domains, you can add a new domain in `_data/domain.yaml`.

Finally, test it locally and open a new PR for adding your package.

Testing locally
---------------

Complete instructions for testing changes locally can be found in the
[GitHub documentation](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/testing-your-github-pages-site-locally-with-jekyll).

The short version of the instructions is:

 - Install Ruby and Bundler usings the appropriate tools for your platform.
 - Run `bundle install` which installs the dependencies listed in the `Gemfile`.
 - Run `bundle exec jekyll serve` which will build the site and serve it locally.

Deploying changes
-----------------

Push changes to master triggers the default GitHub pages build action which
runs Jekyll and deployes the updated website.

