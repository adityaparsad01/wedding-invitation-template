# Wedding Invitation Template

A reusable, mobile-first wedding invitation website based on the original royal maroon-and-gold invitation design. The original wedding repository is not modified.

## Customize a wedding

1. Edit `wedding.json`. It controls the couple's names, parents, dates, event schedule, venue, photos and music.
2. Add the new couple's photos under `assets/photos/` and put their relative paths in `wedding.json`.
3. Add a licensed music file under `assets/music/` and set `music.src` in `wedding.json` if you want background music.
4. Preview the site through a local web server. For example:

   ```bash
   python3 -m http.server 8080
   ```

   Then open `http://localhost:8080`.

5. Deploy the repository with GitHub Pages (Settings → Pages → Deploy from a branch → `main` → `/ (root)`).

## Configuration fields

- `groom`, `bride`: names and family details.
- `dateLine`: compact date text shown on the envelope and opening slide.
- `schedule`: array of days, each with a date and an array of `{ "name", "time" }` events.
- `venue`: venue name, full address, Google Maps URL and optional venue photo.
- `photos`: optional relative paths for `cover`, `couple`, `haldi` and `venue` images.
- `music.src`: optional relative path to a music file. Use music you own or are licensed to use.
- `ganeshaImage`: optional path for the opening Ganesha artwork.

Empty photo and music paths are supported. Their sections or controls are hidden automatically. Keep the schedule concise so it fits the invitation's vertical layout.

## Project structure

```text
index.html
wedding.json
assets/
  image12.webp       # opening Ganesha artwork
  image16.webp       # decorative venue illustration
  photos/            # add each wedding's photos here
  music/             # add licensed music here
```

## New wedding workflow

Copy the repository or create a new repository from this template for each wedding. Change `wedding.json` and replace only the wedding-specific media. The original source project remains separate.
