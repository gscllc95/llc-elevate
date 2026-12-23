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

## Firebase

The public department directory and department detail views are a single-page app in `public/`.
Posts and CMS content are stored in Firestore. The approved initial administrator is
`gscllc95@gmail.com`; the email allowlist is enforced in `firestore.rules`.

Firebase Authentication must have Email/Password enabled in
Authentication > Sign-in method. The initial admin account must be created in Firebase
Authentication before signing in. Sign-up is not exposed by the app, and non-admin users
do not receive CMS or post-write capabilities.

Firebase Storage was not enabled/billing was not requested. The CMS image editor
compresses uploaded images client-side and stores them in Firestore. Keep compressed
images small enough for Firestore document limits.

## Deployment

`firebase deploy --only firestore:rules,hosting --project llc-elevate`

## Repository decisions

- Eight Stitch departments are represented by one reusable department template and hash routes.
- Firestore rules grant post/CMS writes only to the approved administrator email.
- Public reads are allowed for department and post content.
- No secrets or service account keys are stored in this repository.
