# upwellcreator.com

The website for [Upwell](https://upwellcreator.com), a calm home for independent video creators.
It's a plain static site (HTML, CSS and images, no build step) served by GitHub Pages from the
`main` branch, at the custom domain in `CNAME`.

Upwell's own source code isn't here. Installers and updates are in
[upwell-releases](https://github.com/coloradobonez/upwell-releases).

## What's here

| File | What it's for |
| --- | --- |
| `index.html`, `home.css` | The home page. |
| `privacy.html` | Privacy policy. Google, TikTok and Meta link to it from their sign-in screens, so keep the address. |
| `terms.html` | Terms of service. Also linked from those sign-in screens. |
| `caption.html` | Opened from the QR code in Upwell: shows a caption on the phone, ready to copy into a TikTok draft. The caption travels in the link's `#…` part, which never reaches the server. |
| `version.json` | The newest version, for copies of Upwell from before the built-in updater, which check this file to say an update is out. |
| `style.css` | Shared styles for the privacy, terms and caption pages. |
| `upwell.png`, `turtles.png`, `favicon.png` | The logo, the turtle art and the browser-tab icon. |
| `tiktok….txt` | TikTok for Developers' proof that this site belongs to the Upwell app. Don't remove it. |
| `CNAME` | The custom domain (upwellcreator.com) for GitHub Pages. |

## Making changes

The pages are written in the private Upwell repository's `site/` folder, alongside the app, and
copied here to publish. Change them there first, so the two stay the same.

A change pushed to `main` is live within a minute or two. Keep these addresses working, because
the app and other companies' sign-in screens point at them:

- `https://upwellcreator.com/privacy.html`
- `https://upwellcreator.com/terms.html`
- `https://upwellcreator.com/caption.html`
- `https://upwellcreator.com/version.json`

## Contact

[hello@upwellcreator.com](mailto:hello@upwellcreator.com)
