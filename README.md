# CCH Opportunities

A single-page prototype for a Cadet College student portal that surfaces competitions, research programs, and other opportunities personalized to a cadet's major and interests.

## Features
- Personalized dashboard and timeline based on selected major/interests
- Searchable, filterable opportunities catalog
- Submission and feedback forms (persisted client-side via `localStorage`)
- Council view showing aggregate submission/feedback stats

## Running locally
This is a static site with no build step — just open `index.html` in a browser, or serve the folder with any static file server.

## Deployment
Deployed via [Vercel](https://vercel.com) from this repository. No build configuration is required; Vercel serves `index.html` as-is.

## Notes
Data (interests, submissions, feedback) is stored in the browser's `localStorage`, scoped per browser/device. There is no backend, so nothing is shared across users yet.
