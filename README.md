<img src="logo.png" width="96" alt="Halo logo">

# Halo for Immich

A cinematic dark theme for the Immich web interface, with a floating frosted-glass sidebar, spaced rounded photos and a compact search bar. Pure CSS, with no external fonts or images.

![Theme preview](preview.png)

*Photos and names are fictional.*

## Installation

### Option 1: paste the file

1. Open **Administration > Settings > Theme Settings > Custom CSS**.
2. Paste the whole content of `halo-immich.css`.
3. Save, then reload the page.

### Option 2: load it from GitHub

Immich 4 blocks external stylesheets by default, so it needs a policy file first. `immich-helmet.json` is the default policy of Immich 4.0.1, plus this repository on jsDelivr.

1. Put `immich-helmet.json` next to `docker-compose.yml`, then add this to the `immich-server` service, keeping the existing lines:

   ```yaml
   environment:
     IMMICH_HELMET_FILE: /config/immich-helmet.json
   volumes:
     - ./immich-helmet.json:/config/immich-helmet.json:ro
   ```

2. Run `docker compose up -d`.
3. Replace the custom CSS with this line, at the very top:

   ```css
   @import url("https://cdn.jsdelivr.net/gh/Nino763/immich-seance@main/halo-immich.css");
   ```

After an Immich update, compare the file with the new default policy.

## Customization

Variables can be overridden below the `@import` line, or edited at the top of the file:

```css
:root {
    --s-name: "Photos";
    --s-radius-photo: 0px;
}
```

| Variable | Purpose | Default |
| --- | --- | --- |
| `--s-name` | Name at the top left | `"Immich"` |
| `--s-backdrop` | Blurred background image | `none` |
| `--s-backdrop-dim` | Background darkness (`0` to `1`) | `.45` |
| `--s-accent` | Buttons, active page | `#fff` |
| `--s-radius-photo` | Rounded photo corners | `12px` |
| `--s-photo-gap` | Extra space around photos | `3px` |
| `--s-photo-zoom` | Zoom on hover (`1` for none) | `1.04` |
| `--s-blur` | Frosted glass strength (`0px` for slow devices) | `28px` |

To use a photo from the library as the background, open it in Immich and copy the ID at the end of the address:

```css
--s-backdrop: url("/api/assets/PHOTO_ID/thumbnail?size=preview");
```

## Compatibility

- `seance-immich.css` is the former name of this theme. It still works but no longer receives updates.
- Tested with the Immich 4.0.1 web interface in Chromium.
- Applies to dark mode only. Light mode is unchanged.
- Has no effect on the Immich mobile app.

---

Independent project, not affiliated with Immich.
