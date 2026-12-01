# Rabindranath Mishra — Portfolio

A responsive, single-page professional resume for GitHub Pages. It leads with career experience and expertise, includes selected LinkedIn recommendation summaries, and uses personal projects to showcase hands-on maker and builder interests.

🌐 **Live site:** https://rabindranath-mishra.github.io/my-resume/

## Deploy to GitHub Pages

The workflow in `.github/workflows/deploy-pages.yml` publishes the static site after every push to `main`. You can also start a deployment manually from the **Actions** tab.

For the first deployment, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**. After the deployment workflow succeeds, the site is available at `https://rabindranath-mishra.github.io/my-resume/`.

## Updating the content

Edit `index.html` to update the profile, experience, education, project descriptions, links, or skills. The project cards link directly to the public repositories.

The page uses plain HTML and CSS with no build step or JavaScript dependencies. Web fonts are loaded from Google Fonts, with system-font fallbacks.

## Search visibility

The page includes a canonical URL, social sharing metadata, and structured profile data. After deploying, verify the site in Google Search Console and submit `https://rabindranath-mishra.github.io/my-resume/sitemap.xml`. Indexing and search rankings are not guaranteed.

If the site URL changes, update the canonical and social URLs and structured data in `index.html`, as well as `sitemap.xml`. A `robots.txt` for this project would need to be served from the domain root (`https://rabindranath-mishra.github.io/robots.txt`), not this repository's `/my-resume/` path.
