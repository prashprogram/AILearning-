# Developer Guide

## Prerequisites

Before working on the project, make sure the following tools are installed:

- Node.js and npm
- A code editor such as Visual Studio Code
- A modern browser for manual verification

## Local Setup

From the repository root:

```bash
cd my-react-app
npm install
npm run dev
```

## Recommended IDE Setup

Visual Studio Code is a good fit for this project. Recommended extensions include:

- ES7+ React/Redux/React-Native snippets
- Prettier
- ESLint or Oxlint-compatible tooling

## Folder Structure

- [my-react-app/src](../my-react-app/src): application source files
- [my-react-app/public](../my-react-app/public): static assets served directly
- [my-react-app/vite.config.js](../my-react-app/vite.config.js): Vite configuration
- [my-react-app/package.json](../my-react-app/package.json): scripts and dependencies

## Build Process

Use the following commands during development:

```bash
cd my-react-app
npm run build
npm run lint
```

## Running Locally

The development server can be started with:

```bash
cd my-react-app
npm run dev
```

## Debugging

When debugging locally:

- inspect the browser console for runtime errors
- review the Vite terminal output for compilation issues
- verify that the development server is still running

## Coding Standards

Follow these lightweight conventions:

- keep components focused and small
- use clear and descriptive names
- keep styles co-located with the component where practical
- prefer simple, readable code over clever abstractions

## Naming Conventions

- components use PascalCase, for example `App`
- helper files and modules use camelCase
- CSS files use the existing project style and remain scoped where possible

## Architecture Patterns

The current project uses a straightforward component-based architecture. As the application grows, consider introducing:

- feature-based folders
- shared UI components
- centralized state management if needed
- clearer separation between views and business logic

## Branch Strategy

Use short-lived feature branches for changes. A typical flow is:

1. create a branch for the change
2. implement and validate locally
3. open a pull request with a clear summary

## Pull Request Process

A pull request should include:

- summary of the change
- validation steps taken
- notes about any follow-up work

## Versioning

No formal versioning policy is currently defined. When releases are prepared, use clear tags and release notes.

## Dependency Management

Dependencies are managed through npm. Update them deliberately and verify the app still builds after changes.

## Testing

Automated tests are not yet present in the repository. Add tests as the project grows, especially for reusable components and utilities.

## Logging and Error Handling

The current app does not include a dedicated logging framework. Keep error handling explicit in components and surface issues clearly in development.
