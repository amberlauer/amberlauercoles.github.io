# amberlauercoles.com — GitHub Pages version

A static copy of Amber Lauer-Coles's WordPress site, built with Jekyll so GitHub Pages
can host it for free. GitHub builds the site automatically every time you push.

## Pages

| File | URL | Menu label |
|---|---|---|
| `index.html` | `/` | Home (About Me) |
| `contact.html` | `/contact/` | Contact |
| `research.html` | `/research/` | Research |
| `publications.html` | `/publications/` | Publications |
| `meaningful-colorization-of-scanning-electron-microscope-images.html` | same path | False Color SEM |
| `net_designer.html` | `/net_designer/` | net_designer |
| `vmesa.html` | `/vmesa/` | VMESA |
| `download-2.html` | `/download-2/` | VMESA → Download |
| `how-to-2.html` | `/how-to-2/` | VMESA → How To |

The URLs match the old WordPress site, so existing links keep working.

## Editing

- **Page text:** edit the HTML below the `---` block at the top of each page file.
- **Menu:** `_data/navigation.yml`.
- **SEM gallery:** `_data/sem_gallery.yml` (one entry per image, with its caption).
  Put a new image in both `assets/images/` (full size) and `assets/thumbs/` (small, ~640px).
- **Site title, header image:** `_config.yml`.
- **Look and feel:** `assets/css/style.css`; the page frame is `_layouts/default.html`.

## Publishing on GitHub Pages

1. Push this folder to a GitHub repository.
2. In the repository, open **Settings → Pages**, set **Source** to *Deploy from a branch*,
   pick `main` and `/ (root)`, and save. The site appears at the address shown there.
3. Until the custom domain below is set up, the site lives at
   https://amberlauer.github.io/amberlauercoles.github.io/, which is why `_config.yml` has
   `baseurl: "/amberlauercoles.github.io"`. **Change it to `baseurl: ""` when you switch
   to amberlauercoles.com**, or the links will break.

`amberlauer-coles.WordPress.2026-02-16.xml` is the WordPress export the site was copied
from. It is kept in the repository but left out of the published site.

### Using amberlauercoles.com

1. In **Settings → Pages → Custom domain**, enter `amberlauercoles.com` and save
   (GitHub adds a `CNAME` file for you).
2. At your domain registrar, replace the current WordPress records with GitHub's:
   `A` records for `@` pointing to `185.199.108.153`, `185.199.109.153`,
   `185.199.110.153`, `185.199.111.153`, and a `CNAME` record for `www` pointing to
   `<username>.github.io`. If the domain was bought through WordPress.com, change these
   in its domain settings (or transfer the domain out).
3. Once DNS has updated, tick **Enforce HTTPS**.

## Previewing locally (optional)

```sh
gem install jekyll
jekyll serve
```
Then open http://localhost:4000.
