Portfolio website (static, no build step)

Open index.html in a browser to view it.
Edit your content in the CONFIG block near the bottom of index.html (name, projects, screenshots, live links, certificates, contacts).

Project screenshots: put images in a folder such as projects/ahroms/ and list them in that project's images: [ { src: "projects/ahroms/login.png", alt: "Login screen", caption: "Login screen" } ].
Live link: set live: { url: "https://..." } on a project. Leave it empty to hide the Live badge and button.

To put it online, upload this whole folder to a static host such as GitHub Pages, Netlify or Cloudflare Pages.
Fonts (Manrope, JetBrains Mono) load from Google Fonts; the page falls back to system fonts offline.
