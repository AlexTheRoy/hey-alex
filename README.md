# Hey Alex

Review page for the Hey Alex email reply drafts. A scheduled run checks the work inbox, writes reply drafts to Gmail, and publishes this page with the latest run so each draft can be reviewed and sent.

## Files

- `index.html` is the whole page: markup, styles and script in one file.
- `vercel.json` sets the response headers (no caching for run data, no search indexing).
- `config.example.json` shows the shape of `config.json`.

## Not in this repo

- `config.json` holds the inbox address and the Google client ID.
- `d/<key>.json` holds the latest run. The file name is the private link key and the contents are email drafts, so it must never be committed.

Both are added by the scheduled run when it publishes the site, and both are listed in `.gitignore`.

## Deploys

The site is published by the scheduled run, which includes the run data. Git deploys are turned off in `vercel.json` (`git.deploymentEnabled: false`) because a build from this repo alone has no run data and would replace the working site with an empty one.
