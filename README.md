git clone https://github.com/YOUR-USERNAME/mandal-app.git
cd mandal-app
mkdir docs
# Copy 4 files into docs/:
# - ganpati-mandal.html (from ganpati-mandal/ folder)
# - index.html
# - manifest.webmanifest
# - sw.js
git add docs/
git commit -m "Deploy Ganpati Mandal app"
git push -u origin main
