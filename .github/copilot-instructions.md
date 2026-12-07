# DARNA MALL ADMIN — Repository Instructions

You are working only in the separate DARNA MALL administration application.

## Product identity and scope
- Product: DARNA MALL ADMIN, the private operations console for the Tunisian DARNA MALL marketplace.
- Keep this repository separate from the customer/merchant PWA in `darnamall/-darna-mall`.
- Reuse the existing Firebase project `darna-mall-216` and the existing marketplace data. Never create a parallel demo database or seed fake users, stores, products, orders, ratings, messages, or analytics.
- The admin app must never be exposed as a customer or merchant feature. Do not add admin entry points to the customer-facing app.
- Use the admin icon already supplied in this repository (`Darnamalladmin.png`). Preserve the DARNA MALL visual identity.

## Language and interface
- French is the default language; Arabic is the second language.
- The language switch must translate all visible labels, errors, empty states, confirmations, navigation, and accessibility labels.
- Set document direction to LTR for French and RTL for Arabic.
- Responsive, mobile-first PWA. Keep the existing emerald, gold, and white visual direction.
- Make the interface polished and operational, not a static mockup. Never show fabricated metrics or pretend a module is connected when it is not.

## Authentication and authorization
- Use the existing Firebase Authentication project and Google sign-in.
- Every admin route and data operation must require an authenticated user whose document exists at `admins/{uid}` and has `status: "active"`.
- Enforce role and permission checks in Firestore Security Rules as well as in the UI. Hiding a button is not security.
- Never let a browser client create, promote, activate, or edit its own admin record or permissions.
- The first super-admin must be provisioned out-of-band using a trusted Firebase Admin SDK environment. Never put service-account credentials or private keys in this repository.
- Support granular permissions and least privilege. Suggested permission areas: clients, stores, products, orders, featured, reports, support, content, ads, analytics, team, activity, settings.
- Deny access by default. Unauthorized users must be signed out and shown a clear localized message.

## Existing marketplace data model
Use the current schema in the customer app and existing Firestore data:
- `users/{uid}` for customer profiles, where present.
- `stores/{storeId}` for public store profiles; the owner UID is the store document ID in the current implementation.
- `stores/{storeId}/products/{productId}` for store products.
- `stores/{storeId}/ratings/{customerUid}` for store ratings.
- `orders/{orderId}` for orders, including `customerUid`, `sellerUid`, `storeId`, `status`, and timestamps.
- `conversations/{conversationId}` and `conversations/{conversationId}/messages/{messageId}` for customer/merchant chats.
- `admins/{uid}` for admin identities and permissions.
Before implementing any query or mutation, inspect the actual existing app code and Firestore rules. Do not assume optional fields exist; handle missing fields safely.

## Administration modules
Build the modules already listed in the navigation:
1. Dashboard: real counts and recent activity only; show loading, empty, and error states.
2. Clients: search and inspect real client profiles; apply only explicitly authorized moderation actions.
3. Vendors & Stores: inspect stores, publication status, owner details, and products; publication changes must be audited.
4. Products: inspect, search, and moderate listings with confirmation and audit trail.
5. Orders: monitor real orders and their statuses. Do not change order contents or impersonate customers. Any permitted status intervention must be explicit, permission-checked, confirmed, and audited.
6. Featured: manage the real marketplace featured/À LA UNE placements; do not invent campaigns.
7. Reports: review actual user reports and record resolution.
8. Support & Messages: access only conversations permitted to the admin role; preserve message history and audit sensitive access.
9. Mall Content: manage actual published content with preview and confirmation.
10. Ads: manage real ad records only when an ad system exists; otherwise clearly mark the module as not configured.
11. Analytics: derive metrics from actual marketplace data; disclose unavailable metrics rather than fabricate them.
12. Team & Permissions: list admins and manage roles only for users with the appropriate high-level permission. Never permit self-escalation.
13. Activity Log: append-only audit records for sensitive admin actions.
14. Settings: expose only real configured settings.

## Security, privacy, and reliability
- Read the existing `firestore.rules` and `storage.rules` before proposing changes. Do not weaken customer/merchant access rules to make the admin UI work.
- Any admin-only write must be enforced server-side through secure rules or a trusted backend. If the required backend is absent, keep the operation read-only and explain what is missing.
- Validate all inputs, constrain queries, paginate large collections, and handle Firestore index/permission errors.
- Never expose private customer data unnecessarily. Do not log passwords, tokens, secrets, or full sensitive message contents.
- Add audit records for admin actions with actor UID, action, target, timestamp, and minimal before/after metadata. Audit records must not be editable by ordinary admins.
- Never hardcode fake sample records or display placeholder values as real data.
- Do not add payment processing or financial actions unless explicitly specified and safely implemented.

## Development workflow
- Make focused, complete changes in this repository only unless explicitly asked otherwise.
- Preserve working authentication and the existing Firebase configuration.
- Do not copy the customer app wholesale. Reuse its data contracts and services, not its customer UI.
- Keep secrets out of source control. Firebase web configuration is not a substitute for Firestore/Storage security.
- Test French and Arabic, RTL/LTR, mobile layouts, sign-in denial, permitted access, loading/empty/error states, and Firestore permission failures.
- Update the README when implementation status changes. Distinguish implemented, connected, and pending features accurately.
- Never claim a feature is deployed or production-ready until the repository and live deployment have both been verified.
