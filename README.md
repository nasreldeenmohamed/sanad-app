# Publisher site for Sanad (AdMob app-ads.txt)

This folder is meant to be published as a **separate GitHub repository** and served via **GitHub Pages** so that AdMob can verify your app using `app-ads.txt`.

## 1. Create a new GitHub repository

- Go to [GitHub](https://github.com/new).
- Create a new **public** repo, e.g.:
  - `sanad-app`, or
  - `optimizeappz.github.io` (if you want the site at `https://optimizeappz.github.io`).
- Do **not** add a README, .gitignore, or license (we’re uploading these files).

## 2. Upload these files to the repo

Upload the contents of this folder so that the **root of the repo** contains:

- `app-ads.txt`
- `index.html`
- `README.md` (this file, optional)

Ways to do it:

- **Git:** clone the new repo, copy `app-ads.txt` and `index.html` (and optionally this README) into the repo root, commit, and push.
- **GitHub web:** in the new repo, “Add file” → “Upload files”, and drag `app-ads.txt` and `index.html`.

Result: the repo root must have `app-ads.txt` at the root (so the URL will be `https://<username>.github.io/<repo>/app-ads.txt`).

## 3. Turn on GitHub Pages

- In the repo: **Settings** → **Pages**.
- Under **Source**, choose **Deploy from a branch**.
- Branch: **main** (or **master**), folder: **/ (root)**.
- Save. Wait a minute or two.

Your site URL will be:

- `https://<your-username>.github.io/<repo-name>/`  
  Example: `https://optimizeappz.github.io/sanad-app/`

Or, if the repo name is `optimizeappz.github.io`:

- `https://optimizeappz.github.io/`

## 4. Check that app-ads.txt is live

Open in a browser:

`https://<your-username>.github.io/<repo-name>/app-ads.txt`

You should see a line like:

`google.com, pub-4053955598639525, DIRECT, f08c47fec0942fa0`

## 5. Set this URL in Google Play & AdMob

- **Google Play Console**  
  - Your app → **Grow** → **App content** (or **Policy** → **App content**).  
  - Set **Developer website** (or the field where it asks for the URL of your app-ads.txt / publisher site) to your GitHub Pages URL **without** a trailing slash, e.g.  
    `https://<your-username>.github.io/<repo-name>`

- **AdMob**  
  - [AdMob](https://admob.google.com) → **Apps** → your app → **App settings** (or **Policy** → where it asks for app-ads.txt / publisher domain).  
  - Use the same **Developer website** URL as above.  
  - AdMob will request `https://<that-url>/app-ads.txt` to verify.

After a few hours (sometimes up to 24–48), AdMob should complete verification. You can re-check status in the AdMob app dashboard.
