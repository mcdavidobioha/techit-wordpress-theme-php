# Tech IT WordPress Theme

A custom WordPress theme built for a Tech IT assessment. It includes templates for the front page, archives, single posts, and 404 pages, with bundled Tailwind CSS.

![Existing preview of the Tech IT WordPress theme](screenshot.png)

## Preview locally

1. Copy this folder into a test site's `wp-content/themes/` directory.
2. In **Appearance → Themes**, activate **Tech IT Assesment Theme** (the name in its WordPress metadata).
3. Add sample posts and open the front page and archives to inspect the templates.

WordPress loads the bundled CSS through [`functions.php`](functions.php); no separate frontend build is needed for the checked-in assets.

**Status:** Historical assessment project. [`style.css`](style.css) records testing through WordPress 6.1 and declares GPL-2.0-or-later for the theme. Modern compatibility has not been verified.
