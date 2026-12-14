# token-pet-site-redirect

GitHub Pages site for the old address `claude-pet.yeongyu.me`. Every page sends visitors to the same path on https://token-pet.brillianttiger.io/ (the site of BrilliantTiger/token-pet).

- `index.html`, `privacy.html`, `a/index.html`: meta refresh and script redirect to the same page on the new address
- `404.html`: any other path, redirected by script with path, query and hash kept
- `robots.txt`, `llms.txt`, `llms-full.txt`: point crawlers and language models to the new address
