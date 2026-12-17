# Field Day GitHub-CI Action Workflows

## Unity WebGL Build `main.yml`

Builds the WebGL player and publishes it to the Vault staging CDN. Three jobs, all of them
calls into the shared `VaultLearningGames/vault-publisher` workflows:

* `build` — `unity-build.yml@v1`. Skipped on `delete` events. Outputs the build as an artifact.
* `preview` — `publish-preview.yml@v1`, `needs: build`. Uploads that artifact with `game: wake`.
* `remove-preview` — `publish-preview.yml@v1`, runs only when `github.event_name == 'delete'`,
  so deleting a branch removes its preview from the CDN.

Triggers: `push`, `delete`, `workflow_dispatch`. There is no branch filter — every branch that is
pushed gets its own build and its own preview.

A build lands at:

    https://builds.vaultlearninggames.org/fieldday/wake/<branch>/

The slug is the `game:` input in `main.yml`, which is `wake` — not `aqualab`, despite the
workflow's display name. The header comment in `main.yml` still cites
`cdn.vaultlearninggames-staging.org`; that host answers 404 and the `builds.` host above is the
live one.

Secrets, all three passed explicitly because `secrets: inherit` does not cross GitHub orgs and
`vault-publisher` lives in another org:

* `UNITY_EMAIL`
* `UNITY_PASSWORD`
* `UNITY_SERIAL`

The Unity version is not set here. `unity-build.yml` reads it from
`ProjectSettings/ProjectVersion.txt`, so bumping the editor in the project is enough.

Publishing to production on Vault is a human action, taken in Vault. Nothing in this repository
deploys to production.

The repository still carries `DEPLOY_DIR`, and the organization still carries the `FIELDDAY_*`
deploy and VPN secrets, from the retired `fielddaylab.wisc.edu` rsync deploy. Nothing on this
branch reads them; they remain because `develop`, `staging` and `production` still do. Do not
configure them for a new project.

## Job export `dbexport.yml`

On a push that changes `DBExport.json` (or on demand), copies that file to
`opengamedata/opengamedata-core` at `games/AQUALAB` on `master`, using `OGD_ACCESS_TOKEN`.

## Hotfix merge `hotfix-merge.yml`

Nightly at 02:00 UTC (or on demand), merges the `hotfix` branch into `staging`.

## Unity Activation `unity-activation.yml`

Manual only (`workflow_dispatch`). Requests a Unity manual activation file (`.alf`) for
2019.4.40f1 and uploads it as an artifact — the personal-license flow described in the
[Unity CI docs](https://unity-ci.com/docs/github/activation). The build no longer uses it: it
activates with `UNITY_SERIAL` instead. Kept for the case where the licence has to be re-acquired
by hand; it is not part of any build path.
