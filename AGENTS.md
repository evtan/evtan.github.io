# AGENTS.md

Guidance for AI agents working on this repo: Evan's personal website and blog, built with Middleman 4 (Ruby) and served by GitHub Pages at evan-tan.com.

## Branches

- `source`: the default branch. All edits and PRs go here.
- `master`: the built site that GitHub Pages serves. It is written by `middleman deploy`. Don't edit it or open PRs against it.

Merging to `source` does not update the live site. Only a deploy does.

## How we work

1. Start from a clean, up-to-date `source` and create a branch, e.g. `fix/...` or `docs/...`.
2. Make the change and keep it to what was asked. Mention other problems instead of fixing them in the same PR.
3. Run the checks below on the branch.
4. Push and open a PR against `source` that says what changed, how it was tested, and what wasn't tested.
5. Wait for the GitHub checks (CodeQL) to pass.
6. Once everything passes, merge with a merge commit and delete the branch: `gh pr merge <number> --merge --delete-branch`. If anything fails, leave the PR open and report it.
7. Confirm the result, e.g. that the Dependabot alerts actually closed.

Ask before deploying, or before closing PRs or deleting branches you didn't create.

## Commands

```sh
bundle install
bundle exec middleman s        # local server at http://localhost:4567
bundle exec middleman build    # writes to build/ (git-ignored)
bundle exec middleman deploy   # publishes build/ to the live site; only when asked
```

## Checks

There is no test suite, so compare the site before and after the change:

- Build `source` and your branch into separate folders outside the repo with `--build-dir=<path>`, then run `diff -r` on them. Only the pages you meant to change should differ. `<updated>` times in `feed.xml` come from file modification times, so ignore those.
- Start `middleman s` and check that the pages load.
- Check that commands really succeeded before trusting a comparison. If a gem update fails, the build still passes using the old gems.

## Deploying

- `deploy` publishes whatever is already in `build/`. It does not build first, so run `middleman build` from an up-to-date `source` beforehand.
- **Deploying removes the custom domain file.** It force-pushes `build/` over `master`, and `build/` has no `CNAME`. After each deploy, restore `CNAME` on `master` with the content `evan-tan.com`, then check that the domain loads. The `CNAME` in the root of `source` is not included in the build.

## Gems and security alerts

- List open alerts: `gh api --paginate 'repos/{owner}/{repo}/dependabot/alerts?state=open'`
- Several alerts often share one gem. Update only the affected gems: `bundle update --conservative <gems>`. Raise their minimum versions in the `Gemfile` and commit it with `Gemfile.lock`.
- Avoid major version jumps that a fix doesn't need. `json` is held at 2.x for this reason.
- Bundler 2.4.1 can fail with "Could not find gem 'prism (= ...)'". Running `bundle lock` first, then `bundle install`, gets past it.
- If a native gem fails with "You have to install development tools first" and `mkmf.log` mentions `libcrypt.so.1`, Homebrew's linker is being used instead of Ubuntu's. Run:

  ```sh
  PATH="$HOME/.rbenv/versions/3.2.0/bin:/usr/bin:/bin" bundle install
  ```

- When a PR replaces Dependabot's own PRs, offer to close them with a comment linking to the new one.
- Ruby is pinned to 3.2.0, which no longer gets security fixes. Dependabot doesn't report this. Upgrade it in its own PR.

## Content

- Posts are in `source/blog/`, named `YYYY-MM-DD-title.html.md`, with `title`, `date`, `tags` and `subtitle` at the top. The template is `data/article_template.yml`.
- Markdown is rendered by Redcarpet, set up in `config.rb`. Indented code blocks are off, so use fenced ones.
- Page templates are in `source/*.erb` and `source/layouts/`; styles are in `source/stylesheets/all.css`.
- Posts are Evan's own writing. Don't reword them unless asked.
