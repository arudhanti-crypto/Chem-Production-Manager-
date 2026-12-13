# ChemOps — Chemical Production Management

Offline-first starter app for an industrial chemical plant.

## Included
- Admin and Staff demo sign-in
- Dashboard with batch and low-stock summaries
- Production register
- Raw material inventory with minimum-stock warning and editing
- Batch tracking with duplicate batch-number check
- QC inspection register (Pending / Pass / Fail / Hold)
- Dispatch register
- Production CSV export and full JSON backup/restore
- PWA service worker for offline app-shell use
- Capacitor configuration for Android packaging

## Demo accounts
- Admin: `vinayakadmin` / `admin123`
- Staff: `staff` / `staff123`

These are demonstration credentials only. Replace them with secure authentication before production deployment. In this starter build, role labels are present but permissions are not yet enforced.

## Run as an installable offline web app
Serve this folder over HTTPS or localhost (service workers do not run from ordinary `file://` URLs). For example:
```bash
npx http-server . -p 8080
```
Open the address in Chrome on Android, then choose **Install app** or **Add to Home screen**. The app shell is cached for offline use. Data is stored in browser localStorage on that device.

## Build an Android APK with Capacitor
Requirements: Node.js, Android Studio, Android SDK and a configured Java/Gradle environment.
```bash
npm install
mkdir -p www
cp index.html styles.css app.js sw.js manifest.webmanifest www/
npx cap add android
npx cap sync android
npx cap open android
```
In Android Studio, build a debug APK via **Build > Build Bundle(s) / APK(s) > Build APK(s)**. For a signed release APK, use **Build > Generate Signed Bundle / APK** and create a signing key. Keep the signing key private and backed up.

## Important production limitations
This is a starter management application, not a validated manufacturing execution system. It does not automatically consume raw materials from a bill of materials, prevent over-dispatch, enforce role permissions, provide multi-device cloud synchronization, or implement validated QC specifications / statutory compliance. Do not use it as the sole safety, quality, or regulatory record until those controls are designed, tested, secured, and approved for your facility. Keep SDS, SOP, batch release and hazardous-material procedures in your approved systems.

## Suggested next development stage
1. Secure user accounts, password hashing and Admin/Staff permissions.
2. Add configurable products, BOM/recipes, material issue and automatic stock ledger.
3. Add cloud API/database sync with conflict handling and audit trail.
4. Add QC specifications, attachments, electronic approvals and batch release.
5. Add dispatch validation, customer master, PDF reports and GST/invoice integration.
