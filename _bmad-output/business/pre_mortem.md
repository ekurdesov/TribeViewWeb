# Pre-Mortem & Key Risks

- List architectural, product, and operational failure modes before shipping features.
- Both Winston (Architect) and the Dev Agent load this file on every task and review.
- [2026-12-23] Static-site deploy drift: .gitlab-ci.yml copies pages and asset folders by name, so a new page or folder deploys to GitHub Pages but 404s on GitLab Pages. Safeguard: any story that adds a top-level file or folder must update the cp lines in .gitlab-ci.yml in the same change, and the review checks this.
