# Preparing a GitHub release

This package is a new Git tree, not a copy of the production repository or its Git history. It contains the runnable browser app, the v25 archive, lockfile, tests, demo audio generator, and optional TouchDesigner callback source.

Before publishing:

1. Confirm the GitHub owner and repository name (suggested: `spirit-crash`).
2. Choose a code license and the copyright holder's public name. [GitHub's licensing guide](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository) explains the difference between a public repo and licensed open source. This draft does not grant a repository-wide license.
3. Decide separately whether to publish your production tracks, artwork, or project files. Review any third-party samples or assets first. The source package runs with generated demo music and credited CC0 archive effects.
4. Verify the [authorship and provenance record](PROVENANCE.md) against the portfolio sample you plan to submit. Keep the source, audio, and AI-use disclosures separate from the choice of license.
5. Review the staged file list with `git diff --cached --name-only`. Use a GitHub no-reply commit email if you do not want your email shown in commit metadata.

For manual upload, create a new empty repository; don't reuse or change the deployment repository that serves the live site. With a license applied and Git authentication already set up, run inside the prepared repo (replace `OWNER` with the real GitHub owner):

```sh
git init -b main
git add -A
git commit -m "Initial Spirit Crash source release"
git remote add origin https://github.com/OWNER/spirit-crash.git
git push -u origin main
```

If the Git repository is already initialized, skip the first line. Do not force-push if the remote has commits. You can also extract the source ZIP and upload its contents through GitHub.

Do not add private audio, exported builds containing private audio, hosting manifests, secrets, cached dependencies, or personal project files to the public repo. GitHub Pages is optional and not configured here. The website's existing domain and deployment are independent of this repo.
