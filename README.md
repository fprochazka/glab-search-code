# glab-search-code

**This tool has moved.** The `glab-search-code` command now ships in [glab-cli-extras](https://github.com/fprochazka/glab-cli-extras). Its documentation is there.

Replace the command. Both packages install a `glab-search-code` executable, so uninstall this one first:

```bash
uv tool uninstall glab-search-code && uv tool install glab-cli-extras
```

What changed for you:

- **Output dir.** Each run writes a new dir under the glab-cli-extras base dir, `<base>/<host>/-/search/<UTC time>-<query>-<hash>/`, instead of `<temp dir>/glab-code-search-<time>/`. `--output-dir` names the dir. Stdout still ends with the `Output directory:` and `Metadata file:` lines; take the paths from there. Progress goes to stderr.
- **File layout.** Files keep their repository paths, `files/<project path>/<file path>`, instead of a flat `project__path__file` name. A file that matched on several lines is downloaded once. `metadata.json` entries add `url` and `hits`, the start lines of the matches, and `hits.json` holds every match with its matched lines.
- **`--max-retries`** is the number of attempts per request, default 5 instead of 3. It also retries a 5xx and a network error, and waits for a rate limit's `Retry-After`.
- **`--hostname` is optional.** The default is the host of the current directory's repository. glab's `config.yml` is no longer read.
- **`--project` and `--group`** are new: they search one project or one group. A search across a group or the whole instance needs Advanced search or Exact code search on the GitLab instance; `--project` works without it.
