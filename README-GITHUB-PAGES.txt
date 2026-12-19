POTCAL.ai website: GitHub Pages guide

WHAT YOU HAVE
This zip is the finished static site. index.html and all files are at the top level (not in a subfolder).
Special files: CNAME (tells GitHub the domain is potcal.com) and .nojekyll (tells GitHub to publish files as they are).
Keep both. Files starting with a dot can be hidden on some computers (on Mac press Cmd+Shift+. in Finder to show them).

PART 1: PUT THE SITE ON GITHUB
1. Sign in at github.com. Click the + (top right) > New repository.
   Name it potcal-website (any name works). Choose Public (free GitHub Pages needs a public repo on a free plan).
   Tick "Add a README file" so the repo is not empty, then Create repository.
2. Unzip potcal-website-github-pages.zip on your computer.
3. In the repo click Add file > Upload files. Drag in EVERYTHING from the unzipped folder
   (index.html, CNAME, .nojekyll, the images and fonts folders, and the rest). Commit changes.
   Tip: if the browser skips folders or dot-files, upload folder by folder, or use GitHub Desktop.
4. Go to Settings > Pages. Under "Build and deployment" choose Source: Deploy from a branch,
   Branch: main, Folder: / (root). Save.
5. Wait 1 to 2 minutes. The site is live at https://YOUR-GITHUB-USERNAME.github.io/potcal-website/ (it may show without styling until the domain is set, this is fine).

PART 2: POINT potcal.com TO IT (DNS at Hostinger)
In Hostinger hPanel go to Domains > potcal.com > DNS / Nameservers > DNS records. Delete any old A record for @ and any
old CNAME for www that point somewhere else (for example Hostinger parking). Then add:

  Type   Name   Value                 TTL
  A      @      185.199.108.153       3600
  A      @      185.199.109.153       3600
  A      @      185.199.110.153       3600
  A      @      185.199.111.153       3600
  CNAME  www    YOUR-GITHUB-USERNAME.github.io     3600

(Replace YOUR-GITHUB-USERNAME with your GitHub username, in lower case, without any @.)
Optional IPv6 (AAAA, name @): 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153.
Do not remove your email (MX) records if you use email on this domain.

PART 3: TELL GITHUB THE DOMAIN, AND TURN ON HTTPS
1. Back in the repo: Settings > Pages > Custom domain: type potcal.com and Save (the CNAME file already says this).
2. Wait for the green "DNS check successful" message. DNS usually works within 15 to 60 minutes, but can take up to 24 to 48 hours.
3. Then tick "Enforce HTTPS". GitHub issues the free certificate by itself. This can take up to an hour after DNS works.
4. Open https://potcal.com and https://www.potcal.com (www forwards to potcal.com).

PART 4: ACTIVATE THE CONTACT FORM (one time)
The form sends mail through FormSubmit.co, a free third-party service, to partnerships@potcal.com. No server or account is needed.
1. Open the live site, fill in the form once and press Send message.
2. FormSubmit sends one activation email to partnerships@potcal.com. Open it and click "Activate Form".
   (Check the spam folder.) Until you do, no enquiries are delivered. The very first test message is kept and delivered after activation.
3. Send another test and confirm it arrives. From then on every enquiry arrives as an email, and replying goes to the visitor.
Good to know: visitors' form details pass through FormSubmit's servers on the way to your inbox. Mention this in a privacy policy.
If FormSubmit is ever down, the page shows a message asking visitors to email partnerships@potcal.com directly.
Tip: after activation FormSubmit can give you a private random form address (in the activation email) so that your email is not visible in the page code.

THE VIDEO
potcal-explainer.mp4 (60 seconds, 1280x720, about 1 MB, with captions burned in and no sound) plays in the "See POTCAL.ai in action" section.
To replace it later, upload a new file with the same name (and a new video-poster.jpg) in the repo.

UPDATING THE SITE LATER
Repo > Add file > Upload files, upload the changed files with the same names, Commit. The site updates in about a minute.

CREDITS
Photo and illustration credits are in the site footer and in CREDITS.txt. Check the ManyPixels illustration licence before launch.
