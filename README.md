# Hydroponic port log

A small, self-contained 14-port status widget for a hydroponic grower.

## Use

- The grid is 3 rows by 5 columns; the center position in the last row is blocked.
- Edit a port label and choose one status: unknown, sprouting, sprouted, growing, algae, or mold.
- The germination count includes ports marked **발아함** or **생장 중**.
- Previous/next changes the date; **오늘** returns to today's date in Asia/Seoul.
- Values are stored in this browser's local storage, by date. They are not written to Notion and do not sync across browsers or devices.

## Publish with GitHub Pages

Put `index.html`, `README.md`, and `.nojekyll` in the repository root. In **Settings → Pages**, choose **Deploy from a branch**, then select `main` and `/ (root)`. GitHub Pages will publish the static site. GitHub Pages sites are public, so keep personal growing notes out of the source files.

For details, see [Creating a GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site).
