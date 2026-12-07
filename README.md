# DARNA MALL ADMIN

Separate administration app for DARNA MALL. French is the default language; Arabic is available.

## Initial foundation
- Responsive emerald, gold and white interface
- Uses the existing Firebase project darna-mall-216
- Google sign-in
- Admin access gate: requires admins/{uid} with status: "active"
- Dashboard count queries for users, stores, products and orders
- PWA manifest

## Security before production
The first super-admin must be provisioned using a trusted Firebase Admin SDK environment. Never allow browser users to create or edit their own admin role. Firestore Security Rules must enforce granular permissions server-side. The UI currently blocks order edits by design; orders are for monitoring only.

This is the first UI/auth foundation, not the completed production admin backend. Modules, granular permissions, audit logging, secure provisioning and reviewed Firestore rules are still required before production use.
