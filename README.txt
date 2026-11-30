SNAPBOOTH: SEPARATED FILES

This is SnapBooth split into HTML, CSS, JavaScript, and image files.

RUN IN VS CODE

1. Extract the ZIP. In VS Code choose File > Open Folder and select the extracted snapbooth folder, not just index.html.
2. Install the Live Server extension if you don't have it already.
3. Right-click index.html and choose Open with Live Server (or click Go Live).
4. Allow the camera when your browser asks. Demo mode and photo uploads also work without a camera.

If you prefer, open a terminal in the snapbooth folder, run python -m http.server 8000, and visit http://localhost:8000 in your browser.

Opening index.html directly as a file may not give the camera permission. The editor itself shows code, not the working app.

index.html: page structure
css/styles.css: styling
js/: JavaScript, including config.js (Supabase configuration), camera, filters, and app logic
assets/lenses/: lens images

Keep all folders together. To update an existing Netlify site, unzip this file and drag the complete snapbooth folder onto the site's Deploys page. If deployed through Git instead, commit and push the complete folder to the connected production branch.

Camera access requires HTTPS (or localhost). Face tracking downloads its model from the internet. Try the camera and lenses on a real phone after deployment.

RETAKING PHOTOS

On the strip editor, choose Retake. Select Retake all photos to take a new set, or Retake one photo and choose its thumbnail. Use the camera, demo mode, or upload a replacement. The other photos and your strip edits stay in place when replacing one photo. Use Back in the booth to cancel and return to your current strip.
