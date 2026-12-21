# ShopApp Angular Frontend

Angular 16 ecommerce frontend practice project with routing, forms and UI components.

**Repository:** `shopapp-angular-frontend`  
**Technology:** Angular 16, TypeScript, npm, Angular CLI  
**Visibility:** Public  

Frontend learning project; backend must be configured separately.

[Original detailed guide](README.vi.md)

## Key features

- Angular application scaffold with development, build and test scripts.
- Ecommerce-oriented client project.

## Project workflow

Start Angular workspace → configure target API → navigate screens and forms → build client.

## Repository structure

| Path | Purpose |
| --- | --- |
| [`src/`](src/) | Angular source |
| [`angular.json`](angular.json) | Angular workspace settings |
| [`package.json`](package.json) | Dependencies and scripts |

## Getting started

Use the GitHub **Code** menu to copy the current clone URL, clone the repository, and open its root folder. Follow the environment and project-specific instructions below.

From the repository root, use an isolated development environment and the commands appropriate for your platform.

```bash
npm ci
npm start
# Open http://localhost:4200
```

Use npm run build to create distributable assets and npm test for the configured test runner. Backend functionality was not verified. Existing Angular CLI guide is retained.

## Verification checklist

Run npm build/test scripts with compatible Node and check browser navigation, form validation and unavailable backend responses.

These are recommended verification steps, not a claim that this README update executed builds, tests or device integration. Record the environment, inputs and observed results before relying on the project.

## License and attribution

No root-level license file was found during this review. Do not assume permission to redistribute; retain original credits and check licenses in nested projects, external libraries and assets.
