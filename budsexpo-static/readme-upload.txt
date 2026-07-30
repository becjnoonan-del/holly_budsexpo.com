BUDSEXPO — HOW TO PUT THIS WEBSITE ONLINE (GoDaddy cPanel)
==========================================================

You do NOT need any software, command line, or technical knowledge.

1. Log in to GoDaddy and open cPanel, then click "File Manager".
2. Open the folder called  public_html
3. If there are old files in there from a previous site, delete them.
4. Click "Upload" and upload the ZIP file you were given.
5. Back in File Manager, right-click the uploaded ZIP and choose "Extract".
   IMPORTANT: extract it INSIDE public_html, so that the file "index.html"
   sits directly in public_html — not inside an extra folder.
6. Delete the ZIP file once it has been extracted.
7. In File Manager click "Settings" (top right) and tick
   "Show Hidden Files (dotfiles)". You should see a file called  .htaccess
   in public_html. It must be there — it makes page links and HTTPS work.
8. Visit your domain. The site is live.

WHAT'S IN THE FOLDER
--------------------
index.html      The website itself (all text, meta tags and Google/AI
                search data are already inside this file).
assets/         Images, styles and scripts. Do not rename anything here.
.htaccess       Server rules: HTTPS redirect, page routing, compression,
                caching. Hidden by default — do not delete it.
robots.txt      Tells search engines they may index the site.
sitemap.xml     List of pages for Google. Update the date if content changes.
llms.txt        Summary of the site for AI search engines.
favicon.ico     The little icon in the browser tab.
og-image.jpg    The preview picture shown when the site is shared.

UPDATING LATER
--------------
Re-export from the project and repeat steps 4-6. Old files are safely
replaced; the file names contain a unique code so browsers always pick up
the newest version straight away.

DOMAIN
------
The site is configured for  https://budsexpo.com
If the domain ever changes, the address must also be updated inside
index.html, sitemap.xml and robots.txt.
