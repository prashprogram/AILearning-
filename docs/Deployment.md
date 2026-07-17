# Deployment Guide

## Infrastructure Overview

The current repository is a static front-end application. It can be deployed as a set of static assets without a server-side runtime.

## Environments

| Environment | Purpose | Notes |
| --- | --- | --- |
| Local | development and debugging | uses the Vite dev server |
| Preview | temporary validation | can be created on a static hosting provider |
| Production | user-facing deployment | served from built static files |

## Static Build Output

The production build is generated into the `dist/` folder by running:

```bash
cd my-react-app
npm run build
```

## Docker

Docker support is not currently included in the repository.

## Kubernetes

No Kubernetes manifests are present.

## Hosting Recommendations

The build output can be deployed to any static host, including:

- Vercel
- Netlify
- GitHub Pages
- Azure Static Web Apps

## CI/CD

A CI/CD pipeline is not yet defined in the repository. A future workflow should at minimum:

- install dependencies
- run linting
- run the build
- publish the static output to a hosting provider

## Secrets and Configuration

No secrets are currently required by the application. If future features introduce environment-based configuration, store sensitive values in the hosting provider’s secret store rather than in source control.

## Monitoring

The repository does not yet include monitoring or observability tooling. Any production deployment should add uptime checks and basic error monitoring.

## Rollback Strategy

Because the app is static, rollback is typically done by redeploying a previous build artifact or restoring the prior hosting configuration.

## Disaster Recovery

Recommended recovery steps:

1. keep the repository and build artifacts versioned
2. retain deployment configuration in source control
3. document any hosting-specific rollback steps
