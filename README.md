# DARNA MALL ADMIN

Standalone administration PWA for DARNA MALL. French is the default language; Arabic is available.

## Implemented
- Responsive emerald / gold administration interface.
- Google sign-in with an active-admin allowlist check at `admins/{uid}`.
- Live Firebase dashboard counts for users, stores, products and orders.
- Read-only searchable tables for clients, stores, products and orders.
- Mobile sidebar, French / Arabic language switch and PWA manifest.
- No fake records and no destructive actions in the current admin UI.

## Firebase project
The app uses the existing Firebase project `darna-mall-216`.

### First administrator setup
1. Deploy the Firestore rules in `firestore.rules` after reviewing them against the current customer-app rules.
2. In Firebase Console > Authentication, enable Google sign-in and add the deployed admin app hostname to Authorized domains.
3. Sign in once with the intended Google account so Firebase Authentication creates its user record.
4. In Authentication > Users, copy that account's UID.
5. In Firestore, create the document `admins/{UID}` with at least:
   ```json
   { "status": "active", "role": "super_admin", "name": "Mall Admin" }
   ```
6. Reload the admin app and sign in again.

The first admin record must be created by a trusted project owner through Firebase Console or Firebase Admin SDK. This browser app never creates or promotes administrators. Never place service-account keys or private credentials in this repository.

## Firestore security
`firestore.rules` is a merged reference ruleset that preserves the customer app's existing user/store/order/chat permissions and adds read access for active administrators. It intentionally keeps admin role documents immutable from clients. Review and test it in the Firebase Emulator / Rules Playground before publishing it to the live project. Do not replace production rules blindly.

## Current limitations
- Clients, stores, products and orders are currently read-only in the admin interface.
- Featured placement, reports, support, content, ads, analytics, team management and audit history are UI sections only; they are not represented as completed backend features.
- The admin account allowlist check is not a substitute for Firestore rules. The server-side rules remain the security boundary.
- Order status changes, deletion, moderation, role editing and bulk operations are deliberately not exposed yet.
