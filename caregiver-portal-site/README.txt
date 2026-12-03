CAREGIVER PORTAL: ADDING IT TO YOUR WEBSITE

1. Copy the "caregiver-portal" folder into the root of your website repo:
   D:/PersonalWebsite/NovaEbrahimi.github.io/caregiver-portal

2. Open _config.yml. If it has a "jekyll-minifier:" section, add the folder
   to its exclude list so Jekyll doesn't re-minify the app's code, e.g.:

   jekyll-minifier:
     exclude: ["robots.txt", "assets/js/search/*.js", "caregiver-portal/**"]

   (Keep whatever is already in your list; just add the last entry.)

3. Test locally:
   bundle exec jekyll serve
   then open http://localhost:4000/caregiver-portal/

4. Commit and push. The live address will be:
   https://novaebrahimi.com/caregiver-portal/

   Design gallery (all screens side by side):
   https://novaebrahimi.com/caregiver-portal/?gallery

5. In your case study page, point the prototype iframe and link at
   /caregiver-portal/ instead of the figma.site address.

Notes
- Everything in the folder uses relative paths, so it works in any folder name.
- Images were converted to WebP (15 MB down to about 0.3 MB).
- The app's font (DM Sans) loads from Google Fonts.
