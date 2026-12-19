# Working in .github

Write the organization profile, [manifesto](MANIFESTO.md) and [vision](VISION.md)
in German first. Keep their [English profile](profile/README.en.md),
[manifesto](MANIFESTO.en.md) and [vision](VISION.en.md) in sync.
Distinguish the vision from shipped features and check claims against the
[roadmap](https://github.com/notbs-org/core/blob/main/ROADMAP.md).

Branding:
- The product name is "Not Another Business System". Use it in prose; do not
  shorten it to NABS there. NABS stays only in the browser tab title and the logo
  of the application.
- Technical identifiers keep their lowercase form, for example `nabsctl`, `nabs-*`
  crates and the `notbs-org` organization. Do not rename them in prose edits.
- Link to https://notbs.org (English: https://notbs.org/en/), the organization
  https://github.com/notbs-org, [Discussions](https://github.com/orgs/notbs-org/discussions) and the roadmap above.
- The former name and organization (erp4us, erp4us-org) appear only in historical
  records such as changelogs and merged pull requests.
Run `python3 scripts/check.py` before opening a pull request.
