# Stray To Safe — Final Website

## Included features
- Responsive homepage and illustrated rescue/adoption sections.
- Satellite imagery only. The Street Map layer and layer switcher have been removed.
- Requests GPS permission automatically when the map loads; if allowed, centers the map at the visitor's coordinates and displays a blue live-location marker.
- A button to request live location again.
- Click-to-pin animal reporting with animal type, optional name, details and photo upload.
- Reports and photos are stored locally in the visitor's browser for demonstration.
- Mark an animal as adopted to remove its active map marker.
- Blue Cross of India adoption/fostering link and service portal link.
- Contact number 7826932033 and WhatsApp link.

## Blue Cross of India links
- Adoption & fostering: https://bluecrossofindia.org/Adopt-Foster.html
- Official service platform: https://platform.bluecrossofindia.org/

Blue Cross of India operates in Chennai, Tamil Nadu. Adoption availability and procedures must be confirmed with Blue Cross directly. Stray To Safe is not affiliated with Blue Cross.

## Publish on GitHub Pages
1. Extract this ZIP.
2. Upload `index.html`, `styles.css`, `app.js`, and `README.md` to the root of your repository, replacing the old files.
3. Commit the changes and wait for GitHub Pages to publish.
4. Open https://josegethub1122.github.io/Stray-To-Safe/

## GPS
The site must run on HTTPS (GitHub Pages does) or localhost. Visitors must explicitly allow location access. If permission is denied, the map remains usable manually.

## Data limitation
Reports are stored in localStorage on the current browser only. A Firebase/backend connection is required to share reports and photos across devices and users.

## Map imagery
Satellite imagery uses Esri World Imagery. Attribution is displayed on the map. An internet connection is required.
