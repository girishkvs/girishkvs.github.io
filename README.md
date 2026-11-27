# Girish Konda

Personal portfolio for [girishkonda.com](https://girishkonda.com/), hosted on GitHub Pages.

A text-first personal profile built with HTML and CSS, with a responsive layout.
No build step, runtime framework, or external fonts are required. Reading and
navigating the site do not depend on JavaScript. The homepage and project
pages use the same optional Cloudflare Web Analytics beacon.

## Preview locally

From this directory:

```powershell
python -m http.server 8080 --bind 127.0.0.1
```

Open `http://127.0.0.1:8080`.

The analytics hostname is `girishkonda.com`, not localhost. Local previews are
not production traffic; an analytics hostname/CORS rejection does not prevent
the page from working.

## Traffic analytics

Cloudflare Web Analytics is installed manually using the same non-blocking
module snippet and site identifier in `index.html`,
`projects/mcp-pacemaker/index.html` and `projects/rostrum/index.html`. The
value in `data-cf-beacon` is a public website identifier, not an account
login or API credential.

- The website stays on GitHub Pages. Nameservers stay at Spaceship.
- Do not enable a Cloudflare proxy, WAF, Bot Fight Mode, Turnstile, or visitor
  challenge as part of this analytics setup.
- Analytics being blocked or unavailable must not block access to the page.
- Page measurements cover visits and pageviews from direct, search, social,
  and other entry routes, starting when the beacon is deployed on each page.
  The slide PDFs do not run the beacon, and no download tracking is added.
- Ad blockers, disabled JavaScript, and failed beacon requests can cause
  undercounting. These are not complete server-access logs or unique-person counts.
- Cloudflare does not currently log query strings or support UTM/custom-event
  reporting. Keep the existing Short.io event links for QR-versus-printed-route
  counts; do not treat those redirect counts as identical to site pageviews.
- Cloudflare documents seven days of unsampled beacon retention, sampled or
  aggregated reporting, and access to the previous six months of data. Export
  reports when a longer record is needed.

References: [manual setup](https://developers.cloudflare.com/web-analytics/get-started/#sites-not-proxied-through-cloudflare)
and [coverage, sampling, and retention](https://developers.cloudflare.com/web-analytics/faq/).

## Update the site

- Edit `index.html` for the biography, recent news, work experience, education,
  publications, projects, open-source contributions, security research,
  standards/community participation, talks, and reviewing, judging or community roles.
- Keep `projects/mcp-pacemaker/index.html` a short product overview, not a
  copy of the operational documentation. Aim for 200–250 main-content words,
  with a hard cap of 275 including the collapsed demo caption.
- Link both published release lines: 2.1.2 is current 2.x (`latest`), and
  1.3.2 is maintained 1.3.x (`legacy`). Use their exact npm version URLs
  and link the full guides for setup, upgrades and removal.
- The demo GIF (`demo-2.1.0.gif`) was recorded with 2.1.0. It is not evidence
  for 1.3.x, a speed benchmark, or general cross-editor compatibility.
- Keep MCP Pacemaker as the featured project. rostrum is a regular project
  record on the homepage, linked to `/projects/rostrum/`.
- Keep `projects/rostrum/index.html` to the same limits as the Pacemaker
  page: 200–250 main-content words, with a hard cap of 275 including the
  demo caption. Link the exact PyPI version URL for the current release and
  the README for setup.
- The rostrum demo GIF (`demo-0.1.0.gif`) is the README demo from the v0.1.0
  tag: a 58-second synthetic demo talk, not a benchmark. The Conf42 figure
  (a single 60-minute take cut to 33 minutes) was approved for publication by
  Girish on 19 Oct 2026; the published recording runs 32:35.
- Keep the homepage's `ProfilePage` / `Person` metadata aligned with visible
  public facts. Its `sameAs` list matches the "Find me online" links. Add
  `ScholarlyArticle` entries only once a paper is published with a working DOI.
- Keep the completed San Francisco speaking entry distinct from upcoming
  appearances. Its `Slides (PDF, 15 pages)` link points to the reviewed
  presented-slide export at `talks/sreday-san-francisco-2026-10-02.pdf`.
  Keep that PDF unchanged; it excludes notes and backup slides.
- The completed Conf42 entry links the YouTube recording and
  `talks/conf42-feature-flags-2026-10-15.pdf`, the exact 24-page PDF uploaded
  to Conf42 as the talk's slides. All 24 slides were presented, and it has no
  notes or backup slides. Keep that PDF unchanged.
- The public contact address is `hello@girishkonda.com`, linked with `mailto:`
  in the Contact section. Other mailbox addresses require separate approval.
- Stack contact links in Email, LinkedIn, and GitHub groups, with each link on
  its own line and both GitHub profiles together.
- Edit `styles.css` for layout and presentation.
- Update `favicon.svg` for the site icon.
- Keep claims and contribution statuses supported by their linked public sources.
- Distinguish confirmed talks from submitted proposals, and workshop reviewing
  from main-conference reviewing. Do not describe a reviewer-pool registration
  or an application as completed professional service.
- Keep review invitations distinct from accepted assignments or completed reviews.
  An accepted reviewer role with reviews in progress can be listed as
  `Reviewer · year`. Leave reviewer pools off until a manuscript is assigned.
  Do not publish manuscript titles, review-system links, or confidential review material.
- Keep reviewer entries brief: venue, role, year, and at most a short topic
  description. Leave out review counts, submission dates, and process detail.
- Do not link speaker, reviewer or judge certificates, or credential pages.
- Distinguish community participation and open contributions from formal governance
  roles, maintainership, or merged work. Recheck linked PR statuses when updating.
- Verify the publisher and repository of a package listing before linking to it.
- Employment headings contain company names; teams and organizations belong in
  the descriptions. Use the resume to check facts, roles, and dates, not as copy
  to paste. Write short personal summaries rather than an achievement-bullet inventory.
- Do not add unverified revenue, financial, or customer details.
- Put code PR links in Open source, and specification proposals (MCP SEPs,
  OpenTelemetry semantic conventions) in Standards & communities. Use visible
  labels in `#number` format and descriptive accessible labels.
- List papers with the venue and status the organizers give: "Accepted, to
  appear" until published. Show a DOI as text until it resolves, then link it.
- Security research lists only credits a project has published. Leave out
  advisories still in triage or private, and any count of private reports.
- Keep Recent to the last two months, newest first, one line and one link
  per item.
- Link speaking appearances to the actual session/speaker page, and link Usher
  to its official VS Code and Edge listings.
- Do not add private documents, credentials, unpublished manuscripts, or personal
  contact details that have not been approved for publication. Do not link a
  résumé, CV or other unlisted documents.

## GitHub Pages

Publish the `main` branch from the repository root. The `.nojekyll` file tells
GitHub Pages to serve the files without Jekyll processing.

The `CNAME` file declares `girishkonda.com` as the custom domain. Each page's
canonical and Open Graph URLs, the sitemap location in `robots.txt`, and
the URLs in `sitemap.xml` must use the same domain. Project page routes
are `/projects/mcp-pacemaker/` and `/projects/rostrum/`.

Configure the custom domain in GitHub Pages before pointing DNS at GitHub.
The apex domain uses GitHub Pages' published A records; `www` is a CNAME to
`girishkvs.github.io`. Preserve unrelated DNS records and enforce HTTPS once
the certificate is ready.
