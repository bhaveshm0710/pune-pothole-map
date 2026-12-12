# Pune pothole map

The live map of potholes and open drains found by the **Road Hazard** phone app (AI road hazard detection,
VIT Pune EDI project). An AI model on a dashboard-mounted phone spots potholes and places each one from the
phone's GPS; a team member checks every pothole from its photo before it appears here.

**The map:** https://bhaveshm0710.github.io/pune-pothole-map/

- Shows confirmed, reported and repaired potholes with photo, location, street and priority, and a spreadsheet
  download. It refreshes every two minutes.
- The data comes from the project's database (Supabase), read with its public read-only key. This page cannot
  change anything.

## How it is published

`.github/workflows/publish.yml` publishes `index.html` on GitHub Pages and writes `config.js` from the repository
secret `SUPABASE_PUBLISHABLE_KEY`. The page itself is kept in the main project (`web/dashboard/index.html`) and
copied here when it changes.
