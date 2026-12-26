# KRACK donation website

A lightweight, responsive static donation page for GitHub Pages.

## Before publishing

1. The NOWPayments widget iframe identifier was copied from the widget embed code you supplied.
2. Verify the widget still loads while signed out / in a private browser window.
3. Your screenshot exposed the account API key. Revoke or regenerate that secret in NOWPayments before publishing.
4. Never add your secret API key, IPN secret, private key, seed phrase, or wallet recovery phrase to this repository.
5. Confirm the donation widget's payout settings and supported networks in NOWPayments.

## Publish with GitHub Pages

1. Sign in at https://github.com.
2. Create a **public** repository named `krack-donations`.
3. Upload `index.html` to the repository's top/root level.
4. Open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch `main` and folder `/ (root)`, then save.
7. Wait for the Pages deployment to finish. Your address will look like:
   `https://YOUR-GITHUB-USERNAME.github.io/krack-donations/`

## Local preview

Open `index.html` in a browser. Some browser privacy settings or extensions may block third-party iframes; test the published page as well.

## Updating

Edit `index.html`, commit the changes to `main`, and GitHub Pages will redeploy the site.
