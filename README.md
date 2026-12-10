# Pondok Cina fieldwork: photo map story

A one-page scrolling photo map story. It's built with Leaflet (open source), with CARTO/OpenStreetMap street tiles and Esri satellite imagery.

## Files
- `index.html`: the whole page. The story stops are in the `STOPS` list near the bottom.
- `photos/`: the photos, resized for phones.

## Add a stop
1. Put the photos in `photos/`, for example `fieldwork-3a.jpg`, `fieldwork-3b.jpg`.
2. Add a line to `STOPS` in `index.html`. One stop can hold any number of photos, all sharing one caption:
   `{ label: "Fieldwork 3", title: "Your caption", photos: ["photos/fieldwork-3a.jpg", "photos/fieldwork-3b.jpg"], lat: -6.36, lng: 106.83, zoom: 17 },`

## Publish free on GitHub Pages
1. Create a public repository on github.com, for example `pondok-cina-story`.
2. Upload `index.html` and the `photos` folder (Add file > Upload files).
3. Go to Settings > Pages, set Source to "Deploy from a branch", choose `main` and `/ (root)`, then click Save.
4. After about a minute the page is live at `https://<your-username>.github.io/pondok-cina-story/`. Use this link for the QR code.
