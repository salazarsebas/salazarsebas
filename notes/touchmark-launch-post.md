# Touchmark launch post

**To do:** publish the launch post on X and LinkedIn.

- [ ] Post on X
- [ ] Post on LinkedIn
- [ ] Link both posts in the [launch discussion](https://github.com/salazarsebas/touchmark/discussions/14)

Touchmark has been live on the [GitHub Marketplace](https://github.com/marketplace/actions/touchmark-impact-cards) since December 5, 2026 (v1.4.4). Attach the social preview image from the Touchmark repository (`docs/social-preview.png`) to both posts.

## X

Most GitHub profile cards show activity: commit streaks, total stars, a trophy for every month you pushed code.

I wanted mine to show impact, and to prove it. So I built Touchmark.

It's a GitHub Action that draws cards for your profile README, and every number on them links back to its source.

https://github.com/marketplace/actions/touchmark-impact-cards

## LinkedIn

Funders and hiring managers spend a few seconds on a GitHub profile. In that time they see streaks, star counts and badges, and none of it says much about what someone actually built or who used it.

I built Touchmark to fix that for my own profile, and today it's open for anyone.

It's a GitHub Action that renders impact cards for your profile README:
- Contributors, forks, package downloads and merged pull requests, pulled from the GitHub API, crates.io and npm.
- A sources line under every card, so a reader can check each figure in one click.
- Awards only appear when they link to public evidence.
- Three themes with real light and dark designs, and a halftone portrait drawn from your avatar.

It runs in your own repository with your own token, so there's no shared server to go down.

Setup is one workflow file and one config file. There's a minimal example here: https://github.com/salazarsebas/touchmark-example

Marketplace: https://github.com/marketplace/actions/touchmark-impact-cards
Repo: https://github.com/salazarsebas/touchmark
