# mdfolio

A personal site and portfolio built entirely on Markdown files. No CMS, no database, no admin portal, no build framework. Content lives as `.md` files on your machine and gets published to private S3 via a single script.

**Live at:** [santdilip.au](https://santdilip.au)

---

## Why

Every personal site stack I looked at involved a trade-off I didn't want to make:

- **WordPress / Ghost** — too heavy, ongoing maintenance, security patches forever
- **Contentful / Sanity** — great CMS but now I'm paying for a database to store blog posts
- **Next.js / Gatsby** — build pipelines for a site that changes once a week
- **Raw HTML** — fine until you have 20 posts and editing means touching every file

I wanted something that felt like writing notes, not operating software.

The insight that unlocked it: **content.json should be an index, not a store.** Post bodies don't belong in a JSON file. They belong in individual `.md` files that get fetched on demand. The index stays small forever regardless of how much content you add.

---

## How it works

```
Local .md files
      │
      ▼
  publish.js
      │
      ├── builds content.json (metadata index only, no bodies)
      ├── uploads .md files to private S3
      └── invalidates CloudFront
                    │
                    ▼
              CloudFront (CDN)
                    │
                    ├── /* ──────── private S3 (HTML/CSS/JS)
                    ├── /content.json ── S3 (60s TTL)
                    └── /content/* ──── S3 (.md files, fetched on demand)
```

The browser fetches `content.json` to build listing pages. When you click into a post or project, `post.html` fetches the individual `.md` file from S3 and renders it with [marked.js](https://marked.dev). No server-side rendering, no API, no Lambda.

---

## Content structure

Everything is a `.md` file with frontmatter. Same pattern across every content type — no special cases.

```
content/
├── about.md
├── posts/
│   ├── published/        ← live on the site after publish.js
│   │   └── my-post.md
│   └── drafts/           ← local only, never uploaded
│       └── wip.md
├── projects/
│   ├── published/
│   │   └── my-project/
│   │       └── README.md
│   └── drafts/
└── links/
    ├── published/
    │   └── interesting-article.md
    └── drafts/
```

The `published/` vs `drafts/` folder convention is the entire publishing workflow. Move a file, run `node publish.js`.

---

## Frontmatter

**Post:**
```markdown
---
title: Your post title
date: 2026-03-01
tags: [cloud, aws]
readTime: 8 min read
---

First paragraph becomes the excerpt automatically.
```

**Project** (`published/project-name/README.md`):
```markdown
---
title: Project Name
type: Category · Subcategory
date: 2026-03-01
tags: [aws, genai]
stack: [Tool1, Tool2, Tool3]
url: https://github.com/you/repo
status: live
---

Short description shown on the listing page.
```

**Link:**
```markdown
---
title: Article Title — Author
url: https://example.com
source: example.com
category: cloud-arch
tags: [Architecture]
---

One sentence on why it's worth reading.
```

**About:**
```markdown
---
name: Your Name
title: Your Title
status: Available for consulting
location: City, Country
email: you@example.com
linkedin: https://linkedin.com/in/you
competencies:
  - Skill One
  - Skill Two
---

Your bio paragraph.
```

---

## Publishing

```bash
# Preview what will be published
node publish.js --dry-run

# Build + upload + invalidate CloudFront
node publish.js
```

`publish.js` reads all `.md` files in `published/` folders, parses frontmatter, extracts the first paragraph as an excerpt, builds `content.json`, syncs files to S3, and creates a CloudFront invalidation. Drafts never touch S3.

---

## Local preview

```bash
node serve.js
# open http://localhost:3000
```

`serve.js` includes drafts in the local preview with a ⚠ Draft banner. It watches `content/` and rebuilds `content.json` automatically on every `.md` save. Patches `site-config.js` to point at localhost and restores it on exit.

---

## Infrastructure

Private S3 bucket + CloudFront with Origin Access Control. No Lambda, no API Gateway, no database.

Managed with Terraform. The entire `infra/main.tf` is S3 + CloudFront — about 150 lines.

```
AWS services used:
  S3          — private bucket, versioning enabled
  CloudFront  — OAC, free plan
  ACM         — TLS cert, us-east-1
```

**Cost: ~$0/month** on a personal site. S3 storage and CloudFront data transfer for a low-traffic site sit comfortably within free tier.

---

## What I removed along the way

The first version had:

- A full browser-based admin CMS (`admin/index.html`)
- Magic link authentication via [Resend](https://resend.com)
- Lambda function for auth + S3 writes
- API Gateway routing `/auth/*` and `/api/*` to Lambda
- `content.json` storing full post bodies (unbounded growth)

All of it gone. The local script + S3 approach is simpler, cheaper, and easier to reason about. The only thing lost is in-browser editing — which turned out to be something I didn't actually want.

---

## Stack

- **Hosting** — AWS S3 (private) + CloudFront
- **Content** — Markdown + YAML frontmatter
- **Rendering** — marked.js (client-side)
- **Publishing** — Node.js script (`publish.js`)
- **Local dev** — Node.js server (`serve.js`)
- **IaC** — Terraform
- **CI/CD** — GitHub Actions (HTML/CSS/JS only, content via publish.js)
- **Fonts** — Syne + Space Mono via Google Fonts
- **No framework, no bundler, no npm dependencies**

---

## Inspired by

The flat-file CMS pattern, the simplicity of Jekyll without the Ruby toolchain, and a general frustration with infrastructure I don't need.
