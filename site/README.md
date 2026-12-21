# cyb.money

The site of CYB: one page, static, no build. `index.html` and `og.jpg` came from `cyb/landing/money` on 2026-11-22 as they stood: the code of cyb.money lives in the repository of CYB.

Check: `python3 -m http.server -d site 8767`, then `python3 ~/cyber/cyber/scripts/cdp.py http://localhost:8767/`.

## live

| | |
|---|---|
| the source | `site/` at the head of `main` of this repository at origin, and nothing else |
| the docroot | `/var/www/html/money-landing/` on front-primary |
| the names | `cyb.money`; `www.cyb.money`, `money.cyb.ai`, `cyb.cash` and `cash.cyb.ai` redirect to it |
| what goes | `index.html` and `og.jpg`; this README stays behind |

Measured on 2026-12-21: the page cyb.money serves, `site/index.html` at origin's head and the copy that stood in cyb are the same bytes (sha256 `22b3cc83…98c49c0`), and a checksum dry run of origin's `site/` against the docroot finds no file that differs.

A site goes live from origin by the machine, never from a working tree: the engine is the apparatus's project [deploy](https://github.com/cyberia-to/apparatus/blob/master/projects/deploy.md), which is accepted and not built yet. Until it runs, the same act by hand, from a clean export of origin's head:

```sh
git fetch origin
rm -rf /tmp/cyb-site && mkdir -p /tmp/cyb-site
git archive origin/main site | tar -x -C /tmp/cyb-site
rsync -azc --delete --exclude README.md --rsync-path "sudo -u cyber rsync" /tmp/cyb-site/site/ front-primary:/var/www/html/money-landing/
```

and then `curl -s https://cyb.money/ | shasum -a 256` equals `git show origin/main:site/index.html | shasum -a 256`.
