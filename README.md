# GitHub Slideshow: GitHub Learning Lab course

My practice repository from the **GitHub Learning Lab "Introduction to GitHub"** course. The course taught the basic GitHub workflow by editing this slideshow site:

- creating a branch
- making commits
- opening and merging a pull request
- working with issues

The site itself is a [reveal.js](https://github.com/hakimel/reveal.js/) presentation built with **Jekyll**. Each slide is a Markdown file in `_posts/`.

## Run it locally

Requires Ruby and Bundler.

```bash
git clone https://github.com/lalitasavale/github-slideshow.git
cd github-slideshow
script/setup        # bundle install
script/server       # serves the slideshow locally
```
