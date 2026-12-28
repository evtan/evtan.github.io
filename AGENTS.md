# AGENTS.md

Guidance for AI agents working on this repo: Evan's personal website and blog, built with Middleman 4 (Ruby) and served by GitHub Pages at evan-tan.com.

## Branches

- `source`: the default branch. All edits and PRs go here.
- `master`: the built site that GitHub Pages serves. It is written by `middleman deploy`. Don't edit it or open PRs against it.

Merging to `source` does not update the live site. Only a deploy does.

## How we work

1. Start from a clean, up-to-date `source` and create a branch, e.g. `fix/...` or `docs/...`.
2. Make the change and keep it to what was asked. Mention other problems instead of fixing them in the same PR. Small changes from the same request can share one PR.
3. Run the checks below on the branch.
4. Update this file in the same PR if needed (see "Keeping this file current").
5. Push and open a PR against `source` that says what changed, how it was tested, and what wasn't tested.
6. Wait for the GitHub checks (CodeQL) to pass.
7. Leave the PR open and tell Evan it is ready, with a summary and anything worth previewing. **Merge only when Evan says to**, even if every check has passed, as there are often more commits to come. Add follow-up changes to the same PR while it is open. If a check fails, report it.
8. When Evan gives the OK, check for commits added since your last test. If there are any, re-run the checks. Then merge with a merge commit and delete the branch: `gh pr merge <number> --merge --delete-branch`. An OK covers that PR only, not later ones.
9. Confirm the result, e.g. that the Dependabot alerts actually closed.

Ask before merging or deploying, and before closing PRs or deleting branches you didn't create.

Evan may be editing files while you work. Check `git status` before committing, commit only the files you changed, and ask about any other edits you find.

## Keeping this file current

Before opening a PR, check whether it makes anything here wrong or incomplete. Update this file in the same PR when the change:

- alters the workflow, commands, deploy process, hosting or Ruby version
- moves files, or changes a layout or style convention listed here
- turned up a pitfall that would cost the next agent time
- follows a lasting preference Evan has stated

Skip it for routine work such as new posts, text edits and small gem updates. Correct or remove outdated lines rather than only adding new ones, and leave out anything that is obvious from the code or git history.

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
- For layout or style changes, look at screenshots of the affected pages at 320, 390, 768 and 1440px wide, and check that nothing scrolls sideways. Wait for the full page load before measuring styles.
- Check that commands really succeeded before trusting a comparison. If a gem update fails, the build still passes using the old gems.

## Deploying

- `deploy` publishes whatever is already in `build/`. It does not build first, so run `middleman build` from an up-to-date `source` beforehand.
- `deploy` force-pushes `build/` over `master`, so anything that exists only on `master` is lost. The custom domain file is kept in `source/CNAME` so that every build includes it. Before deploying, check that `build/CNAME` contains `evan-tan.com`; afterwards, check that the domain loads.

## Hosting

- Cloudflare sits in front of GitHub Pages and handles HTTPS. Its settings are in Evan's Cloudflare account, not in this repo.
- "Always Use HTTPS" is on in Cloudflare. Don't suggest its "Full (strict)" mode or "Enforce HTTPS" in GitHub Pages without checking first: GitHub has no certificate for this domain, so either could take the site down.
- Live pages can differ slightly from the build, because Cloudflare rewrites text that looks like an email address, such as `git@github.com`.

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
- Ruby is pinned to 3.2.0, which no longer gets security fixes. Dependabot doesn't report this. Upgrade it in its own PR; 3.4 is the suggested target, and Middleman's own tests cover it.

## Content

- Posts are in `source/blog/`, named `YYYY-MM-DD-title.html.md`, with `title`, `date`, `tags` and `subtitle` at the top. The template is `data/article_template.yml`.
- Markdown is rendered by Redcarpet, set up in `config.rb`. Indented code blocks are off, so use fenced ones.
- Page templates are in `source/*.erb` and `source/layouts/`; styles are in `source/stylesheets/all.css`.
- Images go in `source/images/` and are linked as `/images/<name>`. Avoid linking to images on other sites, as they can disappear. Some older images still load from `data/` through GitHub.
- The RSS feed is `source/feed.xml.builder`, served at `/feed.xml`. The site address is set in that file.
- Homepage social buttons are in `source/index.html.erb`. Each needs an `aria-label`.
- Posts are Evan's own writing. Don't reword them unless asked.

## Layout and style

- Body text is justified. Headings, code blocks, "Recent Articles" lists and Blog page titles are left-aligned.
- On the Blog page, each date goes on its own line under the title.
- Bullets stay inside the left edge of the text. Use Markdown lists, or put `<li>` inside `<ul>`; a bare `<li>` hangs past the margin.
- Phone and tablet styles are in the `max-width: 768px` block at the end of `all.css`.
- `all.css`, `_header.erb`, `_footer.erb` and most posts use Windows (CRLF) line endings. Keep them, or the diff shows the whole file as changed.
