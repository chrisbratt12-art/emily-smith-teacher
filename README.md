# Emily Smith, Primary Teacher: mini website

A single-page site for supply bookings. Everything lives in this folder:

| File | What it is |
| --- | --- |
| `index.html` | The whole page (text, styles and the small booking-message script) |
| `photo.jpg` | Emily's portrait in the hero |
| `banner.jpg` | Classroom strip under "About me"; also the social sharing image |
| `profile.pdf` | One-page teacher profile, linked from the Downloads section |
| `grab-bag-sample.pdf` | Grab bag sample, linked from the Downloads section (add when ready) |

## Swap the photo

Replace `photo.jpg` with a new file of the same name. A portrait shape works best, roughly 3:4 (for example 600 x 800 pixels). A warm, friendly head-and-shoulders photo against a plain background looks best. Keep the file under about 300 KB so the page loads quickly.

To swap the classroom strip, replace `banner.jpg` (wide, about 1600 x 600). It is also the preview image when the link is shared, so choose something bright and clear.

## Edit the placeholders

Open `index.html` in any text editor and search for `PLACEHOLDER` and `[AGENCY NAME]`. Each one sits inside `<span class="ph">...</span>`, which shows it with a dashed yellow highlight. Replace the whole span with plain text, for example:

```html
<span class="ph">[PLACEHOLDER: how far I can travel]</span>
```

becomes

```html
up to 10 miles
```

Current placeholders: travel area, maths approach, DBS Update Service status and date, safeguarding and first aid training, and the agency name.

House style: British English, and no long dashes. Use commas, full stops or colons instead. Do not add a home address or phone number.

## Downloads

The Downloads section links to `profile.pdf` and `grab-bag-sample.pdf` in this same folder. On the live site, each link hides itself if its file is missing, and the whole section hides if neither file is there. To update a PDF, replace the file and keep the same name.

## Light and dark mode

The page follows the visitor's device setting (light or dark). To force one, add `data-theme="light"` or `data-theme="dark"` to the `<html>` tag.

## Publishing on GitHub Pages

The site is served by GitHub Pages from the **main branch, root folder** (`/`) of the repository, at:

https://chrisbratt12-art.github.io/emily-smith-teacher/

To update it, commit the changed files to `main`. GitHub Pages rebuilds automatically, usually within a minute or two. The setting lives under the repository's Settings, then Pages, then "Deploy from a branch", Branch `main`, folder `/ (root)`.
