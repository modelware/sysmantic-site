# Sysmantic Site

Publish a SysML v2 model as a site on GitHub Pages, rebuilt on every push. The site shows the
model by namespace, by kind (stakeholders, requirements, actions, parts…) and by pattern
(traceability, allocation, decomposition), with how completely the model fills each and what is
missing; each element on a page of its own, with its relationships, diagrams and text; and your
own pages (Markdown, Jupyter notebooks, HTML) with live queries. Visitors need nothing installed.

See it on [Apollo 11](https://www.modelware.io/apollo-11-sysml-v2) and on
[Artemis](https://opencaesar.io/artemis/).

## Use

In the repository's **Settings › Pages**, set **Source** to **GitHub Actions**. Then add
`.github/workflows/site.yml`:

```yaml
name: Site
on: { push: { branches: [main] } }
jobs:
  site:
    runs-on: ubuntu-latest
    permissions: { contents: read, pages: write, id-token: write }
    environment: { name: github-pages, url: "${{ steps.site.outputs.url }}" }
    steps:
      - uses: actions/checkout@v4
      - id: site
        uses: modelware/sysmantic-site@v1
```

`sysmantic.toml`'s `[site]` gives the site its title, logo and pages: see the
[manual](https://github.com/modelware/sysmantic/blob/main/MANUAL.md).

## Inputs

| Input | Default | |
|---|---|---|
| `license` | none | A Sysmantic Professional licence key, for private repositories: `license: ${{ secrets.SYSMANTIC_LICENSE }}`. Public repositories on github.com are free. |
| `version` | `latest` | The Sysmantic version to install, such as `0.6.0`. |
| `path` | `.` | The model's folder (where `sysmantic.toml` is), from the repository's root. |
| `deploy` | `true` | `false` only writes the site into `output`, to publish it some other way. |
| `output` | `_site` | Where the site's files are written. |

The output `url` is the site's address.

## More

[Sysmantic](https://www.modelware.io/sysmantic) checks, evaluates, queries, reviews and publishes
SysML v2 and KerML models from the command line, VS Code, notebooks, CI and AI agents. Its
pull request review is [Sysmantic Review](https://github.com/modelware/sysmantic-review).
