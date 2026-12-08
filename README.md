# www.datacentricse.com

Source of the Data-Centric Systems Engineering website. Built with [Hugo](https://gohugo.io) (v0.171.2, no external theme) and published by GitHub Pages: every push to `main` rebuilds and deploys the site (`.github/workflows/deploy.yml`).

## Where things live

| What | File |
|---|---|
| Home page texts (missions, research areas) | `data/home.yaml` |
| Members (current and former) | `data/members.yaml` |
| Publications (all topics) | `data/publications.yaml` |
| Publication topics (menu + topic pages) | `data/topics.yaml` + `content/publications/<slug>.md` |
| News items | `content/about-us/news/YYYY-MM-DD-short-title.md` |
| Other pages (trainings, projects, open positions, ...) | `content/**/*.md` |
| Menu, contact e-mail, LinkedIn, address | `hugo.toml` |
| Images | `static/images/...` (referenced as `images/...`) |
| Design | `layouts/`, `assets/css/main.css` |

## Common edits

**Add a news item** – create `content/about-us/news/2026-12-08-short-title.md`:

```markdown
---
date: 2026-12-08
---
Our article "[Title]({{< relref "/publications/process-control" >}}#publication-id)" has been published in *Journal*.
```

The three newest items also appear on the home page.

**Add a publication** – add an entry to `data/publications.yaml` (order does not matter, pages sort by year):

```yaml
- id: short-unique-slug            # used as the #anchor
  title: Paper title
  year: 2026
  topics: [process-control, reinforcement-learning]   # slugs from data/topics.yaml
  citation: 'Author, A., & Kummer, A. (2026). Paper title. *Journal*, 12, 100.'
  doi: 10.1016/j.xxx.2026.100000   # optional
  url: https://...                 # optional full-text link
  code: https://github.com/...     # optional
  image: images/publications/short-unique-slug.png   # optional
  abstract: |
    Abstract text...
```

**Change a member** – edit `data/members.yaml`; set `status: former` to move someone to *Former members*. Photo: put the file in `static/images/members/` and set `photo: images/members/name.jpg`.

## Local preview

```bash
hugo server        # http://localhost:1313
```

## Domain

`static/CNAME` holds `www.datacentricse.com`. DNS: `www` CNAME → `datacentricse.github.io`; apex A records → 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153.
