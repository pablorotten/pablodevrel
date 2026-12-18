# Pablo's CV website

Source code deployed on GitHub Pages at pablodevrel.com.

- Live site: https://pablodevrel.com
- Resume page: https://pablodevrel.com/resume

Structure:

- `index.html`, `styles.css` - root CV site
- `resume/` - resume page (single CV used for DevRel and engineering roles)
- `images/` - site images
- `CNAME` - custom domain (pablodevrel.com)

Articles are teaser cards (`.card` in `styles.css`) in the timeline that link
out to dev.to. To add one, copy an existing `.card` block in `index.html` and
swap the cover URL, kicker text and title.

Website assets only. The job-search workspace and private material live in a
separate private repo.
