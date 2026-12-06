# octadion.github.io

Personal research website of One Octadion. Built with Jekyll and AcademicPages; layout adapted from Ziqi Huang's homepage (github.com/ziqihuangg/ziqihuangg.github.io).

## Deploy to GitHub Pages
1. Create a public repository named `octadion.github.io` under the `octadion` account.
2. Upload the contents of this folder to the repository root (or `git init`, commit, and push to `main`).
3. In the repository: Settings > Pages > Build and deployment > Source: "Deploy from a branch", Branch: `main` / root.
4. Wait a few minutes; the site appears at https://octadion.github.io

## Where to edit
- Bio, news, publications, education, experience, services: `_pages/about.md`
- Name, sidebar links, email: `_config.yml` (section `author`)
- Top navigation: `_data/navigation.yml`
- Profile photo: replace `images/profile.jpg` (square)
- Paper thumbnails: `images/paper_teasers/*.png`

## Still to fill in
- News lines marked `TODO` in `_pages/about.md` (IEA/AIE acceptance month, AAAI reviewer months) are commented out. Fill in the month and remove `<!-- TODO:` and `-->` to show them.
