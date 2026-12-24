# Project 02: Azure Static Web Apps with GitHub Actions

A small static website that demonstrates deploying HTML and CSS with Azure Static Web Apps (SWA) and GitHub Actions.

## Why automate deployment?

For a simple static site, files can be uploaded manually to an Azure Storage static website. That works for learning, but repeating the upload after every change is slow and easy to get wrong.

With a configured GitHub Actions workflow, a push to the workflow's selected branch can trigger a deployment. The workflow checks out the repository, builds the site if needed, and publishes the configured output to Azure. No manual upload is needed for each update.

## How the deployment works

1. Create an Azure Static Web App and connect it to the GitHub repository.
2. Select the repository's branch and configure the app's build and output paths. For this plain HTML/CSS site, the repository root contains the site files and no build step is required.
3. Azure can create a GitHub Actions workflow in the repository. Review its settings, especially the branch, app location, and output location.
4. The workflow uses a deployment token to authenticate with the Static Web App. Store deployment credentials as a GitHub Actions secret; never commit them to the repository.
5. Push a change to the configured branch to run the workflow and publish the site.

The workflow file and secret names depend on the setup. A deployment is automatic only after the workflow has been created and configured successfully.

## What Azure Static Web Apps provides

Azure Static Web Apps is a managed hosting option for static web applications. Depending on the selected plan and current service limits, it can provide:

- GitHub Actions deployment integration
- HTTPS and managed TLS certificates
- Global content distribution
- Custom domain support
- Pull request preview environments

Plan features, quotas, and pricing can change. Check the current Azure Static Web Apps documentation before choosing a plan for production use.

## Why choose it over other options?

| Option | Considerations |
| --- | --- |
| Azure Storage static website | A straightforward way to serve static files, but deployment automation and content distribution need to be configured separately. |
| Azure App Service | Can host static content, but its application-hosting features may be more than a static site needs. Pricing depends on the selected plan. |
| Azure Static Web Apps | Includes a workflow-oriented deployment path and static-site hosting features in one service. Review plan limits and features for your use case. |

## Project files

| File | Purpose |
| --- | --- |
| `index.html` | Main page |
| `404.html` | Not-found page |
| `style.css` | Shared light theme and layout |
| `staticwebapp.config.json` | Rewrites not-found responses to `404.html` with HTTP status `404` |

## Run locally

Open `index.html` in a browser, or serve the project directory with any local static file server. No package installation or build step is required.

To check the not-found page through Azure Static Web Apps, visit a URL that does not match a file or route. The custom response is configured in `staticwebapp.config.json`.
