# eesladden.github.io

Emma Sladden's personal portfolio site. Plain static HTML and CSS, with no build step.

## Structure

- `index.html` is the home page: hero, key facts, About, Projects, Education, Skills, Certification and Contact.
- `projects/styleme.html` and `projects/tradetable.html` are the project case studies.
- `styles.css` holds the Industry design-system tokens and components. `site.css` holds the page layout.
- `assets/` holds the headshot and the résumé PDF.
- `project/` and `chats/` hold the original Claude Design handoff, kept for reference.

## Preview locally

    python3 -m http.server 8000   # then open http://localhost:8000

## Deploy to GitHub Pages

1. Create a public GitHub repo named exactly `eesladden.github.io`.
2. Push this repo's `main` branch to it.
3. In the repo, open **Settings → Pages**, set **Source** to "Deploy from a branch", then choose `main` and `/ (root)`.
4. The site goes live at https://eesladden.github.io within a minute or two.

## To do

- Put your LinkedIn profile URL in `index.html`, in the Contact section.
- Check that the GitHub link (`https://github.com/eesladden`) is right.
