# Embodied Learning Architecture — proposal website

Lightweight, dependency-free static site for the ELA Mozilla Fellowship proposal.

## Preview

From this directory, run a local static server, for example:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Deployment

The site is plain HTML and CSS with relative paths, so it is compatible with GitHub Pages without a build step.

1. Commit and push the contents of this directory to a GitHub repository.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the publishing branch and the repository root (`/`), then save.
5. Open the URL GitHub Pages provides and verify the homepage, all six destinations, builder profile, repository links, and mobile layout.

For a local pre-publish check:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Content gaps

The following personal artifacts do not yet have verified URLs and are intentionally not rendered as links:

- Wonder Weavers published books
- Wonder Weavers Interactive Book Creator experiences
- Wonder Weavers Figma prototypes
- Selected learning activities
- Practitioner feedback and development documentation
- Builder portfolio and supporting artifacts

The adjacent Mozilla projects subsection is reserved until projects can be verified. Existing ecosystem capabilities listed on the site are investigation candidates, not confirmed integrations or partnerships.

## Optional enhancements

- Add verified URLs for the personal artifacts listed above.
- Add verified adjacent Mozilla projects when approved for publication.
- Add a custom domain only if one is supplied and configured separately in GitHub Pages.
