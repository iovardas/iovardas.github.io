# Publishing iovardas.github.io

Edit and push the Hugo sources (including the public CV at `static/main.pdf`) in `iovardas/website`. To publish, open [Actions → Publish website](https://github.com/iovardas/iovardas.github.io/actions/workflows/publish.yml), choose **Run workflow** on `master`, and leave the source commit blank to publish the latest `website/master`. Enter a full source commit SHA instead to publish a specific revision or roll back.

The workflow builds with Hugo Extended and deploys only the generated site. The run summary records the source commit. The old HTML and PDFs in this repository are not the publishing source and no longer need to be copied or updated.

**One-time configuration:** In this repository, set **Settings → Pages → Source** to **GitHub Actions**. The Actions secret `WEBSITE_SOURCE_DEPLOY_KEY` holds the private half of a dedicated SSH key; its public half is a **read-only** deploy key on `iovardas/website`. No personal token or write access to the source repository is needed by the workflow.
