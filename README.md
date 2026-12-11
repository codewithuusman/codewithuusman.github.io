# codewithuusman.github.io

Portfolio site of **Muhammad Usman Khan**, Android developer (Kotlin, Jetpack Compose, Kotlin Multiplatform).

Live at **https://codewithuusman.github.io**

## What's here

| File | Purpose |
|---|---|
| `index.html` | The whole site: one page with styles and a little JavaScript inline |
| `assets/Usman_Khan_Resume.pdf` | Resume linked from the "Download resume" buttons |
| `assets/img/usman.jpg` | Profile photo (hero, nav and link previews) |
| `assets/img/svm-*.jpg` | Real Smart Voice Memos screenshots |
| `assets/fonts/Roboto-var.woff2` | Roboto variable font (Latin subset), served from this repo |
| `assets/fonts/OFL.txt` | Font license (SIL Open Font License) |

## Updating the site

- **New project:** copy one `<article class="work">` block in `index.html` and change the text, links and `id`.
- **Real screenshots:** put them in `assets/img/` (about 480px wide) and replace a mockup's `<div class="mock ...">…</div>` with `<img src="assets/img/your-file.jpg" alt="…">`.
- **New resume:** replace `assets/Usman_Khan_Resume.pdf`, keeping the same file name.
- Commit and push. GitHub Pages republishes in about a minute.
