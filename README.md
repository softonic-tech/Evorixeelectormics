# Evorix Electronics

Static HTML website for https://evorixelectronics.com/.
All styles, JavaScript and product images are embedded in index.html.
No package installation, build step, database or environment variables are required.

## Deploy using GitHub and Vercel

1. Extract this ZIP on your computer.
2. Create a GitHub repository and upload the extracted files directly into its root. Upload index.html and vercel.json, not the ZIP itself.
3. In Vercel, choose Add New > Project and import that repository.
4. Use Framework Preset: Other; Root Directory: repository root; Build Command: empty; Output Directory: . (a single dot).
5. Click Deploy.
6. To use your own domain, add evorixelectronics.com in the Vercel project's Settings > Domains and enter the DNS records Vercel shows at your domain provider.

## Preview locally

Open index.html in a browser.

## Current functionality

This package preserves the supplied HTML catalog, search, category filters, product dialogs and browser shopping bag. Online ordering is still a preview as indicated on the page. It does not submit real orders or take payments.

Deployment documentation: https://vercel.com/docs/builds/configure-a-build
