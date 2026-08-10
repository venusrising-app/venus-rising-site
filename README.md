# venus-rising-site

Public web pages for the Venus Rising iOS app, served by GitHub Pages.

| Page | Purpose |
|---|---|
| `index.html` | Landing page linking to the other two |
| `privacy.html` | Privacy policy — **required** by App Store Connect |
| `support.html` | Support page — **required** by App Store Connect |

Plain static HTML, no build step, no dependencies. Edit and push; GitHub
Pages redeploys in about a minute.

---

## Source of truth

The privacy policy text is maintained as Markdown in the app repository at
`docs/legal/privacy-policy-v1.md`. `privacy.html` is generated from it.

**When the policy changes, update the Markdown in the app repo first**, then
regenerate this page — otherwise the two drift apart, which matters because
the App Store review references the published URL while the team reads the
Markdown.

Both files also carry an "Effective date" and "Last updated" line. Update
them whenever the policy changes materially.

---

## Deployment

Enabled under **Settings → Pages**, publishing from the `main` branch,
`/ (root)` folder.

Live URLs:

- `https://venus-rising.github.io/venus-rising-site/`
- `https://venus-rising.github.io/venus-rising-site/privacy.html`
- `https://venus-rising.github.io/venus-rising-site/support.html`

### Custom domain

To serve from e.g. `venusrising.app`, add a `CNAME` file to this repo
containing the bare domain, then point DNS at GitHub:

```
A     @    185.199.108.153
A     @    185.199.109.153
A     @    185.199.110.153
A     @    185.199.111.153
CNAME www  venus-rising.github.io
```

GitHub issues a TLS certificate automatically. Remember to update the URLs
in App Store Connect if the domain changes after submission.
