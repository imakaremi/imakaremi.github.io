# imakaremi.github.io

Iman Makaremi's personal site and blog. GitHub Pages builds it with Jekyll.

## Write a post

1. Copy `_drafts/first-post.md` to a new file in `_drafts/` and write in Markdown.
2. When it's ready, move it to `_posts/YYYY-MM-DD-short-title.md`.
3. Commit and push to `main`. The post appears at `/writing/short-title/`.

Drafts are left off the website, but anything pushed here is readable in the public repo. Keep private drafts uncommitted.

## Preview locally

Needs Homebrew Ruby (`brew install ruby`); the Ruby that comes with macOS is too old.

```bash
export PATH="$(brew --prefix ruby)/bin:$PATH"
bundle install
bundle exec jekyll serve --drafts --livereload
```

Open http://localhost:4000. Leave out `--drafts` to see what will be published.

## Where things are

- `index.html`: home page
- `about.md`: bio
- `_data/patents.yml` and `_data/publications.yml`: the lists behind `/patents/` and `/publications/`
- `_data/open_source.yml`: the projects on `/open-source/`
- `assets/style.css`: colours, fonts and spacing
