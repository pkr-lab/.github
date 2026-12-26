# .github

Zentrale, wiederverwendbare GitHub-Workflows für alle Repos von pkr-lab: automatische Releases aus Conventional Commits eine Prüfung der Commit-Nachrichten auf Pull Requests und eine Prüfung der Verweise auf pkr-lab/docs, außerdem der GitLab-Mirror. Dazu ein lokaler `commit-msg`-Hook.

## Quickstart

Release-Workflow in einem Repo (`.github/workflows/release.yml`):

```yaml
name: Release

on:
  push:
    branches: [main]

permissions:
  contents: write
  issues: write
  pull-requests: write
  packages: write

concurrency:
  group: release-${{ github.ref }}
  cancel-in-progress: false

jobs:
  release:
    uses: pkr-lab/.github/.github/workflows/release.yml@<commit-sha> # <version>
```

Commit-Prüfung (`.github/workflows/commitlint.yml`):

```yaml
name: Commitlint

on:
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  commitlint:
    uses: pkr-lab/.github/.github/workflows/commitlint.yml@<commit-sha> # <version>
```

Prüfung der Verweise auf pkr-lab/docs (`.github/workflows/docs-links.yml`):

```yaml
name: Docs-Links

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
  schedule:
    - cron: "17 5 * * 1"
  workflow_dispatch: {}

permissions:
  contents: read

jobs:
  docs-links:
    uses: pkr-lab/.github/.github/workflows/docs-links.yml@<commit-sha> # <version>
```

GitLab-Mirror (`.github/workflows/mirror-gitlab.yml`):

```yaml
name: Mirror to GitLab

on:
  push:
    branches: ["**"]
    tags: ["**"]
  delete: {}
  schedule:
    - cron: "17 */6 * * *"
  workflow_dispatch: {}

permissions:
  contents: read

concurrency:
  group: mirror-gitlab
  cancel-in-progress: true

jobs:
  mirror:
    uses: pkr-lab/.github/.github/workflows/mirror-gitlab.yml@<commit-sha> # <version>
    secrets:
      GITLAB_MIRROR_REMOTE: ${{ secrets.GITLAB_MIRROR_REMOTE }}
      GITLAB_MIRROR_USER: ${{ secrets.GITLAB_MIRROR_USER }}
      GITLAB_MIRROR_TOKEN: ${{ secrets.GITLAB_MIRROR_TOKEN }}
```

Lokaler Hook: `hooks/commit-msg` nach `.githooks/commit-msg` kopieren, ausführbar halten (`chmod +x .githooks/commit-msg`) und mit `git config core.hooksPath .githooks` einschalten.

## Dokumentation

[Überblick und Eingaben](https://github.com/pkr-lab/docs/blob/main/github-workflows/index.md) · [Releases](https://github.com/pkr-lab/docs/blob/main/github-workflows/03000_Releases/03001_Releases.md)

## Lizenz

MIT, siehe [LICENSE](LICENSE).
