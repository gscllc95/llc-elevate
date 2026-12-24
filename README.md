# LLC ELEVATE

Firebase Hosting SPA for the LLC ELEVATE department website.

## Live

- https://llc-elevate.web.app
- Firebase project: `llc-elevate`
- GitHub: https://github.com/gscllc95/llc-elevate

## Local setup

1. Install Firebase CLI: `npm install -g firebase-tools`
2. Run `firebase login`
3. Run `firebase use llc-elevate`
4. Serve locally: `firebase serve --only hosting`

## Design

The deployed pages are the Stitch reference implementations for the All Departments,
Department Detail, and Department Admin screens. Department Detail is a reusable
template driven by URL hash routes.

## Responsive and navigation

The Stitch pages include responsive overrides for phone, tablet, desktop, and large
TV/ultrawide layouts. Daily Tips and Assignments are dedicated pages in the same visual
system.

## Authentication status

Authentication is intentionally not part of the current design pass. The Firebase
Authentication setup and account wiring are deferred until explicitly requested.

## Deployment

`firebase deploy --only firestore:rules,hosting --project llc-elevate`

## Repository decisions

- Eight Stitch departments are represented by one reusable department template and hash routes.
- Firestore rules grant post/CMS writes only to the approved administrator email.
- Public reads are allowed for department and post content.
- No secrets or service account keys are stored in this repository.
