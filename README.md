# UP Pharmacy Compliance V-Card

Single retail pharmacy disclosure site for Uttar Pradesh, with a mobile-first public profile and one authorized administrator. No selling, ordering, cart, checkout, customer account, payment or delivery functionality.

## Status and important limitations

This is a source implementation plus a private interactive preview. No actual pharmacy, licence, pharmacist, contact details, Google Sheet or Firebase project was supplied. **No live Firebase deployment or Google OAuth connection has been completed.** The preview explicitly uses browser-local drafts; its login shortcut is for design and workflow testing only, not production authentication. It contains no pre-populated medicine records. Do not use the preview URL as the permanent counter QR code.

The production application reads approved profile data and the active, fresh medicine publication from Firestore. Administrative operations run through Firebase callable Cloud Functions, with validation and exact UID authorization. Firebase Hosting predeployment fails if Firebase web config is missing or local preview mode is enabled.

This project is a technical disclosure tool, not government approval, certification, or a replacement for the official licence. Obtain the actual signed UP FSDA direction and clarify required fields, formats, weekly deadlines and display requirements with the concerned Drug Inspector before launch. No official signed UP-specific direction was provided or verified for this build. Price information is configurable. DPCO 2013 paragraphs 24 and 25 address manufacturer/importer price lists, including conspicuous display at the premises; a website alone should not be treated as a substitute. Confirm current amended requirements and whether hospital/in-patient-specific fields apply. Reference: https://www.nppa.gov.in/storage/uploads/pdf/DPCO201303082016pdf-e4be1bc656075da3e44ffbb6462c62ba.pdf and https://www.nppa.gov.in/storage/uploads/tender/c99b75820cf3e516cffeda63f239a121.pdf.

## Project structure

```
dist/                    HTML/CSS/ES modules, public V-Card and /admin
  index.html
  admin/index.html
  assets/config.js       Firebase web configuration and preview switch
  assets/app.js          UI, CRUD, import review, QR and contact actions
  assets/data.js         Firebase and local preview adapters, CSV validation
  service-worker.js      Shell-only offline caching
  manifest.json          Installable app manifest
  offline.html
functions/
  index.js               UID-verified callable operation router, OAuth callback, scheduler
  validation.js          Strict allowlisting and medicine validation
  store.js               Firestore persistence, public projections, versioned stock, audit
  google-sheets.js       OAuth, encrypted refresh tokens, sync, review and export
firebase/
  firestore.rules
  storage.rules
  firestore.indexes.json
scripts/
  set-admin.mjs           One-time admin bootstrap using Application Default Credentials
  verify-production.mjs  Hosting deployment safety check
tests/
  validation.test.mjs
  rules.test.mjs
firebase.json
package.json
```

## Admin route and visibility

The public profile has no Admin Login button or administration link in its navigation or footer. Authorized administrators open the separate **/admin** URL directly (e.g. https://YOUR_PROJECT_ID.web.app/admin). The admin page is marked `noindex,nofollow,noarchive` for search engines. This is a presentation choice, not an access control: Firebase authentication and the exact administrator UID check still protect all admin API operations in production. 

## 1. Local preview

Node.js 22 recommended. Use a local static HTTP server, not file://.

```sh
# Optional design preview only: set previewMode=true and firebaseConfig=null in dist/assets/config.js
cd dist
python -m http.server 8080
```

Open http://localhost:8080/ and http://localhost:8080/admin/. Select **Open local draft workspace**. This is not authentication and must remain disabled for Firebase deployment. Drafts are per browser, not shared. Use the reset local draft action under Compliance records to clear them.

## 2. Create the Firebase infrastructure

1. In https://console.firebase.google.com create or select a project controlled by the pharmacy. Enable billing as required for Functions, Storage and scheduled functions; review pricing and configure budgets/alerts first. Do not place service-account JSON or passwords in the code.
2. Create a Firestore database in an appropriate supported region and enable Firebase Storage. Choose locations according to operational and privacy requirements; the Functions code defaults to asia-south1 (Mumbai).
3. Add a **Web App** to obtain its Firebase web config. In Authentication, enable Email/Password and create the single administrator using the Firebase Console. Copy the UID (not their password). There is no public signup UI; if using Identity Platform, disable self-service signup where available. Even if another account registers through the Firebase API, it has no administrative or private-data permissions.
4. Set the Firebase project config in `dist/assets/config.js`. Paste your own public web-app configuration (apiKey, authDomain, projectId, storageBucket, messagingSenderId, appId); set `previewMode = false`. Do not place a service account or Google OAuth secret there.

```js
export const firebaseConfig = {
  apiKey: "YOUR_WEB_API_KEY",
  authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_BUCKET",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};
export const region = "asia-south1";
export const previewMode = false;
```

5. Install dependencies and sign in to the Firebase CLI.

```sh
npm install
npm --prefix functions install
npx firebase login
npx firebase use --add
```

6. In the Firestore console, create **adminUsers/config**, field **uid** (string), using the exact administrator UID from Authentication, OR run the following script using authorized Google Application Default Credentials. The script refuses to silently replace an existing admin UID.

```sh
gcloud auth application-default login
node scripts/set-admin.mjs YOUR_PROJECT_ID YOUR_ADMIN_UID
```

Only server-side code and Firebase project owners can set this configuration. Never allow client users to edit adminUsers. Rotate an administrator deliberately: revoke/disable the old account, replace adminUsers/config.uid using the Console, and audit the change. Do not share credentials.

7. Enable the cross-service permission for Firebase Storage rules to read the adminUsers/config record in Firestore if prompted on deploying those rules. Resolve this permission via the Firebase console's requested service-agent IAM binding, not public database access.

## 3. Configure Google Sheets OAuth securely

1. In the same Google Cloud project enable **Google Sheets API** and prepare the OAuth consent configuration for the store's account. Select the correct Internal/External audience, add a test user if applicable, and review Google requirements for the requested Sheets scope. Testing-mode refresh tokens can expire; publish/configure the OAuth app appropriately for unattended sync.
2. Create OAuth Client ID of type **Web application**. Register the exact OAuth redirect URL for the deployed function:
   `https://asia-south1-YOUR_PROJECT_ID.cloudfunctions.net/googleOAuthCallback`
   If Firebase prints a different canonical HTTPS URL for that deployed callback, update both Google and GOOGLE_OAUTH_REDIRECT_URI to that exact URL. Use your real Firebase Hosting or custom domain for PUBLIC_SITE_URL.
3. Copy `functions/.env.example` to `functions/.env.YOUR_PROJECT_ID` and fill these non-secret URLs:
   - GOOGLE_OAUTH_REDIRECT_URI
   - PUBLIC_SITE_URL (e.g. https://YOUR_PROJECT_ID.web.app)
4. Store OAuth client ID, client secret and a random 32-byte base64 encryption key in Firebase Secret Manager, using CLI prompts. Do not send these secrets over chat or commit them. Generate the key with `openssl rand -base64 32` in your private terminal, then set the secret. Retain secure recovery/rotation arrangements; rotating the encryption key requires reconnecting Google.

```sh
npx firebase functions:secrets:set GOOGLE_OAUTH_CLIENT_ID
npx firebase functions:secrets:set GOOGLE_OAUTH_CLIENT_SECRET
npx firebase functions:secrets:set GOOGLE_TOKEN_KEY
```

OAuth callback uses a single-use state and PKCE verifier. Google refresh/access tokens are stored as AES-256-GCM encrypted records under server-only privateOAuth. The Sheets scope permits operations on spreadsheets accessible to the authorized account; the application only acts on the selected spreadsheet. Use a dedicated account and share only the intended sheet with it where possible.

## 4. Test before deployment

### Unit tests

```sh
npm test
```

These require no credentials. They cover permanent IDs, stock/expiry validation, duplicate imports, CSV parsing, stale-publication detection, public visibility, price-field applicability and private file path validation.

### Emulator rules tests

Install Firebase CLI packages first and ensure Java requirements for Firestore Emulator are met.

```sh
npx firebase emulators:exec --project demo-pharmacy-test --only firestore,storage "npm run test:rules"
```

Tests exercise anonymous and wrong UID private-data denial, direct client writes denial, published projection reads, active-stock access and private file protection. Validate cross-service Storage rules in the emulator and target project, and confirm IAM binding. The rules test suite is supplied but was NOT run in the authoring environment: Firebase emulator/dependencies and project credentials were unavailable. Do not claim permissions passed until these tests run successfully.

Official references:
- Firebase Rules tests: https://firebase.google.com/docs/rules/unit-tests
- Firestore emulator: https://firebase.google.com/docs/firestore/security/test-rules-emulator
- Secrets and configuration: https://firebase.google.com/docs/functions/config-env
- Hosting quickstart: https://firebase.google.com/docs/hosting/quickstart

### Required staging acceptance checklist

Use a separate staging Firebase project with safe test data and its own OAuth client.
- Unauthorized user and anonymous visitor cannot invoke any admin action; admin UID can sign in, refresh, sign out, and request password reset.
- Admin adds/edits/deletes profile, multiple licences, appointed pharmacist with image, contact/hours, categories, manufacturers, price records, sections and branding. Public profile reflects saved approved fields only. Check uploads, MIME/type and 5 MB limit; ensure private document cannot be retrieved by a visitor.
- Add draft medicines, test validation, expiry and visibility. Confirm draft edits are not live until the publication step. Publish and verify fresh date, search, filter and pagination. Test stale stock (older than seven days), expired medicine and offline mode; never show stock as current.
- Google OAuth connect/disconnect, create and select sheet/worksheet, incorrect headers, duplicate IDs, invalid quantity/date, manual import preview, select modes and confirmation, change the Sheet between preview and confirmation (conflict), export preserving IDs and other rows, verify failed sync leaves the active publication unchanged.
- Set scheduled sync and wait for a Cloud Scheduler invocation. Check actual logs; test automatic import/export with and without automatic publication. Confirm weekly reminder logs and dashboard alert.
- Open QR PNG/SVG, scan with a second device, print counter display from public HTTPS domain. Verify Call, WhatsApp, Maps, vCard share and copy; configure actual contact data first. Enable proper Cloud Storage CORS for your own domain if the browser cannot fetch uploaded images/private PDF blobs or include the logo in downloaded QR PNG. Test readability with chosen QR colors/optional logo.
- Test mobile and desktop browsers, Android/desktop native install prompt where supported, iOS home-screen instructions and offline warning.
- Confirm actual signed instructions, licence display, applicable price list and approval of all data with the local Drug Inspector or responsible licence holder.

## 5. Deploy through Firebase Hosting and Functions

```sh
npm run verify:production
npx firebase deploy --only firestore:rules,firestore:indexes,storage,functions,hosting --project YOUR_PROJECT_ID
```

After the CLI succeeds, configure the exact Hosting origin in Firebase Authentication authorized domains and OAuth settings where required. Test the deployed function URLs and permissions. The Hosting predeploy guard checks for a non-null web configuration and disabled preview. Configure HTTPS custom domain in Firebase Hosting if desired. Set permanent website URL in Pharmacy profile (matching the public Hosting origin), enter verified pharmacy details, upload logo and pharmacist photo, and create all applicable licence and price records. Set the public QR code to the real permanent URL. Keep this preview project private.

## 6. Medicine spreadsheet workflow

Connect Google account in **Admin → Google Sheets**, create a new spreadsheet or select existing spreadsheet by URL/ID and worksheet name. The Google account must have access. The sheet is not published and public visitors never read it.

Required columns (exact headers, case-sensitive):
```
Medicine_ID,Medicine_Name,Brand_Name,Generic_Name,Composition,Manufacturer,Available_Stock,Stock_Unit,Availability_Status,Batch_Number,Expiry_Date,Last_Updated,Public_Visibility
```
Optional MRP, PTR and PTC; PTR/PTC are presented only when hospital/in-patient applicability is enabled. Use ISO date strings (YYYY-MM-DD), integer non-negative quantities; a new template formats ID and date columns as text. Public_Visibility accepts TRUE/FALSE, yes/no or 1/0. Availability_Status accepts Available, Out of stock, Unavailable and Expired. A Medicine_ID must remain unique and permanent. Never reuse a deleted ID for a different medicine. Batch details remain private. The template is downloadable as CSV without a Google connection.

- **Sync now** reads the sheet and checks required headers, duplicates (all duplicate IDs rejected), names, dates, quantities, and visibility. Review counts and errors; choose add-only, update-only, add-and-update or selective import with pagination. No missing Sheet rows are deleted.
- Preview has a short lifetime, spreadsheet fingerprint and medicine revision. Confirm after reviewing; changes between preview and confirmation are rejected. Confirmation may explicitly publish the full current stock. Invalid rows do not become current stock. If precise source-date accuracy is important, correct errors before publication and check the existing retained records.
- **Export** updates matching IDs and appends new ones; preserves unrelated rows and columns. It will not delete removed medicines from Sheets automatically. Review and remove unwanted Sheet rows separately. Spreadsheet edits by humans during export are not transactional; avoid parallel edits while exporting.
- Scheduled synchronization runs hourly in Cloud Scheduler and executes the configured interval in hours (1–168) and import or export direction. A schedule is opt-in; automatic public stock publication is separately opt-in. Automatic import pauses on invalid rows. For a full publication, ensure all existing records have been reviewed and are accurate.
- When disconnected or an API fails, Firestore records and the previous public stock publication remain intact. A stale or unverified stock publication is hidden from public view, but historical records stay available privately. Logs reflect failed or successful operations, not fabricated status. Failed multi-batch writes can leave partial **draft** changes; inspect activity history and retry before publication.

## 7. Technical notes, data model and operations

- Private collections: settings, licences, pharmacists, medicines, categories, manufacturers, priceLists, sections, activities, syncLogs, stockUpdates, adminUsers, privateOAuth, oauthStates, importPreviews, privateMeta and reminders. Firestore rules deny all client reads/writes to them. Callable backend verifies the single UID. Uploaded documents remain in private/licences; uploaded public logo, pharmacist and section photos are intentional public assets only.
- Public projections: published/profile (safe profile fields and current price version), published/stock (pointer and publication timestamp), publicStock/{version}/medicines/{id}, publicPrices/{version}/items/{id}. Access to old versions is denied for visitors. Price snapshots and stock versions use paginated reads. Stock pointer switches only after all snapshot batches succeed.
- Expiry values on/before today's date in India are conservatively excluded from availability. Stale stock is hidden after seven days and direct public stock reads denied by rules. The offline shell caches safe profile info, not live stock. Public pages recheck data periodically.
- Preserve historical stock snapshots and audit logs. Back up Firestore and Storage regularly, enable budget monitoring, and establish a retention policy in consultation with your licensing authority. Dashboard displays the most recent 300 logs; the export functions page through the full operation history. Each stock publication retains its immutable snapshot version reference and count. Data is bounded to 20,000 records per private collection read and 10,000 rows per Sheet import; for larger inventories use a proper paginated admin UI and asynchronous Firestore jobs. Old snapshot versions consume storage, so plan archival retention.
- Licence and pharmacist photos are public only if the associated record is selected for public display. Public image storage paths are intended for non-sensitive public assets; never upload private documents there. Removing an image from the UI does not revoke any previously shared public download link; delete obsolete public objects after reviewing references.
- The stock reminder is a dashboard/operation-log reminder, not an email/SMS delivery system. Scheduler must be deployed. Server-side import/export and UID authorization must be tested in your account.
- PWA manifest includes bundled app icons, theme, standalone mode, and offline shell. Branding controls color and visible logo, and toggles the Install button. To replace the installed PWA launcher icons or manifest app name, replace those assets/manifest before deployment; installed app metadata updates are browser-dependent. Native installability depends on browser and HTTPS. No forced install.
- The frontend is vanilla HTML/CSS/JS with locally bundled Lucide icons and a QR encoder. Firebase SDK is lazy-loaded when configured; fallback does not pretend to be online. QR overlay can reduce scannability: use high contrast and test the printed code. Some browser/host combinations may have limitations with logo-in-PNG fetch/CORS.
- Firestore rules are intentionally non-permissive. Storage validation restricts allowed metadata MIME types and size; for more stringent adversarial uploads, add content scanning/quarantine before publication. Apply Cloud IAM least privilege, rate limits / App Check policy, security monitoring, privacy notice and backups based on your operation. Callable server functions bypass Rules and therefore enforce UID and validate operations independently.
- The source does not include Firebase credentials, a deployed Firebase project, real licence or pharmacist data, verified signed UP order, or a genuine customer medicine sheet. Production readiness requires completing the staging checklist, legal review and security testing above.

## Verification performed in authoring

- JavaScript syntax validation across frontend, service worker, and functions.
- Five passing credential-free validation tests (see tests/validation.test.mjs).
- Local browser review: rendered public profile, admin login and dashboard; added temporary medicine, confirmed local stock publication, saw it on public directory, searched with no match, deleted the temporary record and published empty local stock. No QA medicine data is included in the source or hosted preview.
- Firebase rules suite prepared but not executed; package registry/external Firebase service setup and Google OAuth test credentials not present.
