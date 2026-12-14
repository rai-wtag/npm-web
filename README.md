# npm-web (team-npm)

Demo repository for the dependency scan: `.github/workflows/dependency-scan.yml` runs Trivy and Renovate,
`.github/scripts/flatten.mjs` merges them into one list (package names as Trivy writes them) for DefectDojo.

| File | Packages |
|---|---|
| `web/package.json` + lock | @babel/traverse 7.22.0, path-to-regexp 6.2.1, semver 7.5.1 |
| `scripts/Gemfile` + lock | webrick 1.8.1 |
