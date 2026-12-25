# Ranesh Shankar — Engineering Portfolio

Static HTML, CSS and JavaScript. Five engineering projects, interactive case studies, About Me, skills, and contact links. No build step, packages, API keys, or server required.

## Publish with GitHub Pages
1. Review all public contact details and content in index.html and app.js.
2. Create a public GitHub repository called `rxnesh.github.io` (assuming Rxnesh is your account and you do not already have a user-site repository).
3. Upload the extracted files to the repository root, including `.nojekyll`. Do not upload the ZIP itself.
4. In repository **Settings → Pages**, choose **Deploy from a branch**, branch **main**, folder **/(root)**, then save.
5. Wait for the Pages deployment to succeed. Open https://rxnesh.github.io/.

## Optional custom domain
Own or register your desired domain first. For example, `raneshshankar.com` (availability has not been checked).
- Verify ownership in your GitHub profile Settings → Pages by creating the TXT record GitHub provides at your domain registrar.
- In the portfolio repository Settings → Pages, add the domain under Custom domain and save **before** adding pointing records at your registrar.
- For a root domain, add the four GitHub Pages A records with host `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153.
- For the www subdomain, add a CNAME record with host `www` and target `rxnesh.github.io`.
- Remove only records that conflict with the intended website configuration. Do not remove email-related records.
- After DNS verifies, enable Enforce HTTPS in repository Pages settings.
- GitHub creates the site's CNAME file when you set a custom domain on a branch-deployed website. None is preconfigured because your preferred domain has not yet been specified.

Official docs:
https://docs.github.com/en/pages/quickstart
https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site
https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages

## Customize
Edit HTML for profile, contact and section copy; CSS for the visual design; app.js for project card data, case studies and conceptual demos. Project walkthroughs are illustrative, not original applications; replace general GitHub profile links with exact repository links when confirmed.
