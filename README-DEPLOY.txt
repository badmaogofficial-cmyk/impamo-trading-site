IMPAMO PLATFORM — DEPLOYMENT PACKAGE

IMPORTANT
The website entry file is index.html and must remain at the repository root.
This is a static HTML/CSS/JavaScript website. It does not need npm install,
a framework build command, or a dist/build output folder.

GITHUB
1. Extract this ZIP.
2. Open the extracted impamo_deploy_package folder.
3. Upload ALL files and folders inside it to the ROOT of your GitHub repository.
4. Confirm that index.html is visible at the top level, not inside another folder.
5. Commit the changes to the branch you deploy (usually main).

NETLIFY
Build settings:
- Build command: leave EMPTY
- Publish directory: .
The included netlify.toml sets the publish directory to the repository root.

VERCEL
1. Import the GitHub repository.
2. Framework Preset: Other
3. Build Command: leave EMPTY / Override OFF
4. Output Directory: . (root) / Override OFF if the default static detection works
5. Install Command: leave EMPTY
6. Deploy.

DO NOT upload only the ZIP file to GitHub. Extract it first and upload its contents.
DO NOT put index.html inside an extra nested folder.

TEST
After deployment, open the site's root URL, for example:
https://YOUR-SITE.vercel.app/
The root URL should load index.html.

LIMITATIONS
This app currently uses browser localStorage for demo accounts, products, messages,
and orders. Data is stored separately in each visitor's browser/device. There is no
shared database, secure server-side authentication, or automatic email/SMS delivery.
Do not use real customer passwords or sensitive customer information in this demo.
