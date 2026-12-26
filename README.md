# Solar Release Co. — v17 (Built Site)

This branch contains the **v17 production build** — the deployed static site
with GSAP scroll animations and all 9 images (including `legal_partner_meeting.jpg`).

## Structure

```
index.html                  # Entry point (references assets/index-B-9oaLhL.js?build=13)
assets/
  index-B-9oaLhL.js         # Minified React bundle (~498 KB)
  index-CiwVHdnh.css        # Compiled Tailwind CSS (~90 KB)
images/                     # 9 site images (JPG)
```

## Important

- This is a **built/minified bundle**, not source code.
- The full React source is on the `main` branch (clean rebuild, no GSAP).
- To serve locally: `npx serve .` or `python3 -m http.server`

## Legal Disclaimer

Solar Release Co. is a consumer advocacy organization and not a law firm.
Legal services are provided separately by independent, licensed attorneys
through direct engagement if your case qualifies.
