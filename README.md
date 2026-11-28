# FieldOps — corporate-app

## Overview

FieldOps is an Expo / React Native app for field technicians, built to study mobile device management (MDM). Technicians sign in, see their dashboard and work orders, and check their device's security status. Two parts work together:

1. **Secure credential storage.** The refresh token is stored with [`expo-secure-store`](https://docs.expo.dev/versions/v58.0.0/sdk/securestore/) in the iOS Keychain or Android Keystore, optionally bound to biometrics (Face ID, Touch ID, fingerprint).
2. **Device security policies.** Compliance, biometric requirements, remote access revocation and periodic check-ins. A `json-server` mock backend in `mock-api/` simulates these MDM features.

> **Educational project.** FieldOps does not manage, lock, or wipe the physical device. Enrollment, compliance, policies, and revocation are **simulated** by the mock API. Revocation only revokes access to _this app_.

| Layer          | Technology                                                                            |
| -------------- | ------------------------------------------------------------------------------------- |
| App            | Expo SDK 58, React Native 0.88, React 19.3, TypeScript (strict)                       |
| Navigation     | Expo Router (file-based routes in `src/app/`, `Stack.Protected` guards, `NativeTabs`) |
| Secure storage | `expo-secure-store` + `expo-local-authentication`                                     |
| Device info    | `expo-device`, `expo-constants`                                                       |
| Icons          | `expo-symbols` (SF Symbols on iOS, Material Symbols on Android)                       |
| Mock backend   | Node.js + `json-server` 0.17.4 with custom auth/admin routes                          |

---

## Prerequisites

The app uses native modules and config plugins (biometric-bound secure storage, Face ID permission), so it **does not run in Expo Go**. It runs as a development build (`expo-dev-client`) that you compile locally.

**Both platforms**

- macOS for iOS builds. Android builds also work on Windows and Linux.
- **Node.js 22.13 or newer** (React Native 0.88 requires `^22.13.0 || ^24.3.0 || >= 26.0.0`). `.nvmrc` pins Node 22: run `nvm use`.
- npm (the project uses `package-lock.json`).
- Git.

**iOS**

- **Xcode 26.4 or newer** from the Mac App Store, with an iOS Simulator runtime installed (Xcode → Settings → Components).
- Xcode Command Line Tools: `xcode-select --install`.
- **CocoaPods**: `brew install cocoapods`. Expo runs `pod install` for you.
- Physical iPhone only: an Apple ID added in Xcode → Settings → Accounts, and Developer Mode on the phone.

**Android**

- **Android Studio** with the Android SDK Platform 36, Android SDK Build-Tools, Android Emulator and Platform-Tools (SDK Manager).
- **JDK 17**, for example `brew install --cask zulu@17`.
- Environment variables, in `~/.zshrc` or `~/.bashrc`:

  ```bash
  export JAVA_HOME=/Library/Java/JavaVirtualMachines/zulu-17.jdk/Contents/Home
  export ANDROID_HOME=$HOME/Library/Android/sdk
  export PATH=$PATH:$ANDROID_HOME/emulator:$ANDROID_HOME/platform-tools
  ```

- An emulator (Android Studio → Device Manager) or a physical phone with USB debugging on. Check with `adb devices`.

Before you build for a **physical device**, replace the placeholder bundle ID / package `com.example.fieldops` in `app.json` (`ios.bundleIdentifier` and `android.package`) with an ID that you own.

---

## Running the app

Run these steps in order. The mock API and the app run in two separate terminals.

### Install dependencies

```bash
npm install
cd mock-api && npm run start
```

The server listens on `http://0.0.0.0:3333` and prints the URLs for the simulator, the emulator and your LAN. Keep it running.

Variants (run them inside `mock-api/`):

```bash
npm run dev               # 30-second access tokens, to watch the refresh flow
npm run reset             # restore the seed data (db.json -> data/db.runtime.json)
PORT=3100 ADMIN_API_KEY=my-key npm start
```

json-server writes every change to `mock-api/data/db.runtime.json` (git-ignored). `db.json` stays a clean seed. Run `npm run mock-api:reset` from the project root to start the demo over.

### Configure the API URL (optional)

```bash
cp .env.example .env.local
```

In development the app finds the mock API on its own:

| Target                           | API URL used                                                                               |
| -------------------------------- | ------------------------------------------------------------------------------------------ |
| **iOS Simulator**                | Metro host IP, or `http://localhost:3333`                                                  |
| **Android Emulator**             | Metro host IP, or `http://10.0.2.2:3333` (`localhost` is the emulator itself)              |
| **Physical device** (same Wi-Fi) | Metro host IP. If that fails, set `EXPO_PUBLIC_API_URL=http://<your-computer-LAN-IP>:3333` |

If you change `PORT` in the mock API, set the same value in `EXPO_PUBLIC_API_PORT`. The logic is in `src/services/api/config.ts`, and the sign-in screen footer shows the URL in use. `EXPO_PUBLIC_*` values are inlined at bundle time, so restart Metro after you edit `.env.local`.

### Build and run (terminal 2)

The first run compiles the native app. It takes several minutes. Expo generates `ios/` / `android/` if they are missing, installs the app, and starts Metro on port 8081.

**Android**

```bash
npm run start
npm run android                       # = npx expo run:android (emulator or connected phone)
npx expo run:android --device         # pick a specific emulator or phone from a list
npx expo run:android --device Pixel_9a
```

**iOS**

```bash
npm run start
npm run ios                           # = npx expo run:ios (iOS Simulator)
npx expo run:ios --device             # pick a simulator or a connected iPhone from a list
npx expo run:ios --device "iPhone 17 Pro"
```

On a physical iPhone, Expo asks which Apple development team signs the app the first time.

### Day-to-day: JavaScript changes

After the first build, the app stays installed. For JavaScript/TypeScript changes you only need Metro:

```bash
npx expo start            # then press a (Android) or i (iOS) to open the installed development build
```

Changes reload instantly (Fast Refresh). Press `r` in the terminal to reload, or `m` to open the dev menu.

### Native changes: rebuild

JavaScript reloads do not pick up native changes. Rebuild with the same `run` commands after you:

- install, remove or upgrade a package with native code,
- change `app.json` (plugins, permissions, icons, bundle ID, scheme, splash screen),
- upgrade the Expo SDK.

```bash
npm run prebuild && npx expo run:android
npm run prebuild && npx expo run:ios
```

`prebuild` regenerates the native folder from `app.json` so the change is applied. If a build still uses stale native code, add `--no-build-cache` to the `run` command.

### Updating dependencies

```bash
npx expo install <package>      # add a package (never npm install <package>): picks the SDK 58 compatible version
npx expo install --check        # list packages that do not match the installed Expo SDK
npx expo install --fix          # upgrade them to the compatible versions
npx expo-doctor                 # diagnose dependency and config problems
```

After any dependency change that touches native code, rebuild both platforms as shown in step 6.

### Release builds (optional)

```bash
npx expo run:android --variant release
npx expo run:ios --configuration Release
```

Release builds bundle the JavaScript and do not use Metro, so the API URL cannot be auto-detected. Set `EXPO_PUBLIC_API_URL` in `.env.local` before you build. Android release builds also block cleartext HTTP by default, so they cannot reach the `http://` mock API unless you serve it over HTTPS.

---

## Alternative: build from Xcode or Android Studio with Expo prebuild

Use this method to build and debug from the native IDEs instead of `npx expo run:*`. `ios/` and `android/` are generated by [Continuous Native Generation](https://docs.expo.dev/workflow/continuous-native-generation/) and are git-ignored. **Never edit them by hand**: the next prebuild deletes your changes. Configure native behavior in `app.json` and config plugins instead.

### Generate the native projects

Start the mock API first (see [Running the app](#running-the-app), steps 1–3). Then:

```bash
npx expo prebuild                    # both platforms; also runs pod install for iOS
npx expo prebuild --platform ios     # iOS only
npx expo prebuild --platform android # Android only
```

Prebuild deletes and recreates the native folders on each run. Useful flags:

| Flag                                 | Effect                                                                  |
| ------------------------------------ | ----------------------------------------------------------------------- |
| `--no-clean`                         | Apply changes to the existing native folders instead of recreating them |
| `--no-install`                       | Skip npm and CocoaPods installs (then run `npx pod-install` yourself)   |
| `-p, --platform <all\|android\|ios>` | Generate only one platform                                              |

Run prebuild again whenever you change `app.json` or add, remove or upgrade a native package.

### Start Metro (terminal 2)

```bash
npx expo start
```

Keep it running. The development build loads its JavaScript from this server.

### iOS with Xcode

1. Open the workspace (not the `.xcodeproj`):

   ```bash
   xed ios                              # or: open ios/FieldOps.xcworkspace
   ```

2. Select the **FieldOps** scheme and a simulator (for example iPhone 17 Pro) or your connected iPhone.
3. Physical iPhone only: in the **FieldOps** target → Signing & Capabilities, select your team.
4. Press **Run** (⌘R). The app launches and connects to Metro. If it shows the development launcher, tap the server listed under "Development servers".

### Android with Android Studio

1. Open the `android/` folder:

   ```bash
   open -a "Android Studio" android
   ```

2. Wait for the Gradle sync to finish.
3. Select the `app` configuration and an emulator or connected phone.
4. Press **Run** (⇧F10). The app launches and connects to Metro. If it shows the development launcher, tap the server listed under "Development servers".

**Or from the terminal with Gradle:**

```bash
cd android
./gradlew assembleDebug                                   # build the debug APK
adb install -r app/build/outputs/apk/debug/app-debug.apk  # install it on the running emulator / phone
cd ..
npx expo start                                            # then press a to open the app
```

For a phone connected over USB, `adb reverse tcp:8081 tcp:8081` lets it reach Metro on your computer.

---

## Demo accounts

All demo users share the same password. Data comes from `mock-api/db.json`.

| Name          | Email                            | Password        | Device           | Policy                                                      | Expected result                                         |
| ------------- | -------------------------------- | --------------- | ---------------- | ----------------------------------------------------------- | ------------------------------------------------------- |
| Maria Alvarez | `maria.alvarez@fieldops.example` | `FieldOps!2026` | d-2001 (iOS)     | **Field Secure** v3: biometrics required, offline blocked   | Signs in after a biometric prompt (full biometric flow) |
| James Chen    | `james.chen@fieldops.example`    | `FieldOps!2026` | d-2002 (Android) | **Field Standard** v2: biometrics optional, offline allowed | Signs in, also on devices without biometrics            |
| Priya Nair    | `priya.nair@fieldops.example`    | `FieldOps!2026` | d-2003 (iOS)     | Field Secure: device **already revoked**                    | Sign-in blocked with `DEVICE_REVOKED`                   |
| Tom Becker    | `tom.becker@fieldops.example`    | `FieldOps!2026` | d-2004 (Android) | **Quarantine** v1: `deviceAllowed: false`                   | Sign-in blocked with `DEVICE_NOT_ALLOWED`               |

The phone that signs in is treated as that employee's enrolled device. The server records its reported model, OS, and app version. Maria needs enrolled biometrics on the simulator / emulator (see [Biometrics](#biometrics)). Use James on a device without biometrics.

The admin endpoints use the header `X-Admin-Key: fieldops-demo-admin` (override with `ADMIN_API_KEY`).

---

## Project structure

```text
src/
  app/                 Expo Router routes only; each file re-exports a screen
    _layout.tsx        Providers + Stack.Protected auth guard
    sign-in.tsx        Public sign-in route
    (app)/             Signed-in area: NativeTabs (Dashboard, Work Orders, Security, Settings)
  screens/             Screen components, one folder per feature
  components/          Reusable UI (ui/ primitives, tab stack, ProtectedContent, work-order row)
  constants/theme.ts   Design tokens: colors (light/dark), spacing, radius, fonts
  contexts/            SessionProvider: session state, foreground and periodic check-ins
  hooks/               useResource, useProtectedAccess, useTheme, useColorScheme
  services/
    api/               Base URL resolution, HTTP client (auth, refresh, errors), typed endpoints
    auth/              Session manager: login, restore, refresh, logout, policy enforcement
    secure-store/      expo-secure-store credential storage + biometric capability
    device/            Device report + compliance evaluation
  types/               API models and module declarations
  utils/               Formatting helpers
mock-api/
  db.json              Seed data (users, devices, policies, work orders, audit logs)
  server.js            json-server with auth, admin and data-scoping routes
assets/                App icons and splash image
app.json               Expo config: bundle IDs, plugins (secure store, Face ID permission)
.env.example           Template for .env.local (API URL, port, check-in interval)
```

---

## Demonstration walkthrough

1. `npm run mock-api:reset && npm run mock-api`
2. Open FieldOps and sign in as **Maria**. Her policy requires biometrics, so FieldOps stores the refresh token with biometric access control and asks for Face ID / fingerprint once to verify it.
3. The **Dashboard** shows the greeting, work-order status tiles, the "Up next" list, and a device security row.
4. Open **Work Orders**, then a work order, to see customer details and the description.
5. Open **Security** (Device Security Status). It shows Managed, Compliant, biometric status, storage backend, policy v3, and the last check-in.
6. Open **Settings → Administration · demo only**, then tap **Simulate remote access revocation** and confirm.
7. Tap **Sync device policy now** in the banner, pull to refresh, or wait for the next check-in (every 30 s, and whenever the app returns to the foreground).
8. FieldOps gets `403 DEVICE_REVOKED`. It leaves the protected area, erases both secure-store entries, and shows **"Access revoked"** on the sign-in screen.
9. Try a protected screen, for example the deep link `fieldops://work-orders/wo-5101`, or sign in again. Access stays blocked.

Simulate the IT admin from a terminal:

```bash
# Revoke
curl -X POST http://localhost:3333/admin/devices/d-2001/revoke -H 'X-Admin-Key: fieldops-demo-admin'
# Restore (old sessions stay invalid; the user must sign in again)
curl -X POST http://localhost:3333/admin/devices/d-2001/restore -H 'X-Admin-Key: fieldops-demo-admin'
# Publish a new policy version (e.g. require biometrics for James)
curl -X PATCH http://localhost:3333/admin/policies/pol-standard -H 'X-Admin-Key: fieldops-demo-admin' \
     -H 'Content-Type: application/json' -d '{"requireBiometrics": true}'
```

If a policy starts requiring biometrics while a session has no biometric protection, the next sync ends that session and asks the user to sign in again.

---

## Biometrics

### iOS

- `NSFaceIDUsageDescription` comes from the `faceIDPermission` option of the `expo-secure-store` and `expo-local-authentication` plugins in `app.json`.
- Biometric items use `requireAuthentication: true` + `WHEN_PASSCODE_SET_THIS_DEVICE_ONLY`. They need a device passcode, never migrate to another device, and become unreadable if the enrolled Face ID / Touch ID set changes.
- iOS does not prompt when the item is created, so FieldOps reads it back once after saving to prove the binding works.
- **Simulator:** Features → Face ID → **Enrolled**. When prompted, choose **Matching Face** (or Non-matching Face to test failure).

### Android

- `expo-local-authentication` adds `USE_BIOMETRIC` / `USE_FINGERPRINT`. `allowBackup` is `false` in `app.json`.
- Biometric items use an AES-GCM Keystore key that requires BiometricPrompt (Class 3 / `BIOMETRIC_STRONG`) for both encryption and decryption, so Android also prompts when the token is saved.
- FieldOps checks `canUseBiometricAuthentication()` first and refuses weak (Class 2) biometrics.
- **Emulator:** set a screen lock, then enroll a fingerprint in Settings → Security. Run `adb -e emu finger touch 1` to simulate a touch.

If biometrics are unavailable, the sign-in and Security screens explain why. When the policy requires biometrics, sign-in is blocked.

---

## Real integrations vs. simulations

| Feature                                                  | Real or simulated                                                 | Where                                                                |
| -------------------------------------------------------- | ----------------------------------------------------------------- | -------------------------------------------------------------------- |
| Refresh-token storage in iOS Keychain / Android Keystore | **Real**                                                          | `src/services/secure-store/secure-credential-store.ts`               |
| Biometric binding of the stored token                    | **Real**: the OS shows the prompt and releases the secret         | same                                                                 |
| Biometric availability checks                            | **Real**                                                          | `src/services/secure-store/biometrics.ts`                            |
| Access token in memory only; refresh on expiry / 401     | **Real** app logic                                                | `src/services/auth/session-manager.ts`, `src/services/api/client.ts` |
| Login, tokens, sessions                                  | **Mock**: opaque random tokens, plain-text passwords in `db.json` | `mock-api/server.js`                                                 |
| Device enrollment, compliance, policies, policy versions | **Simulated MDM**                                                 | `mock-api`, `src/services/device/compliance.ts`                      |
| Remote access revocation                                 | **Simulated**: revokes app sessions only                          | `POST /admin/devices/:id/revoke`                                     |

**Not production-ready (by design):** plain-text passwords, no refresh-token rotation, a static admin key, and HTTP instead of HTTPS. A real deployment would use an identity provider, short-lived signed tokens with rotation, TLS, and a real MDM / EMM (for example Intune, Jamf, or Android Enterprise).

---

## Mock API reference

| Method | Endpoint                         | Auth                              | Purpose                                                      |
| ------ | -------------------------------- | --------------------------------- | ------------------------------------------------------------ |
| GET    | `/health`                        | none                              | Liveness                                                     |
| POST   | `/auth/login`                    | none                              | `{ email, password, device }` → tokens, user, device, policy |
| POST   | `/auth/refresh`                  | none                              | `{ refreshToken }` → new access token + latest device/policy |
| POST   | `/auth/logout`                   | none                              | `{ refreshToken }` → 204, session invalidated                |
| GET    | `/devices/:id`                   | Bearer                            | Own device only                                              |
| PATCH  | `/devices/:id`                   | Bearer                            | Check-in; only telemetry fields are writable                 |
| GET    | `/policies/:id`                  | Bearer                            | Own device policy only                                       |
| GET    | `/workOrders`, `/workOrders/:id` | Bearer                            | Scoped to the employee                                       |
| GET    | `/auditLogs`                     | Bearer                            | Employee's security events, newest first                     |
| POST   | `/admin/devices/:id/revoke`      | Admin key, or Bearer (own device) | Simulate remote revocation                                   |
| POST   | `/admin/devices/:id/restore`     | Admin key                         | Undo revocation                                              |
| PATCH  | `/admin/policies/:id`            | Admin key, or Bearer (own policy) | Change a policy flag; bumps `policyVersion`                  |

Error codes: `AUTH_REQUIRED`, `VALIDATION_ERROR`, `INVALID_CREDENTIALS`, `TOKEN_EXPIRED`, `INVALID_TOKEN`, `INVALID_REFRESH_TOKEN`, `SESSION_REVOKED`, `DEVICE_REVOKED`, `DEVICE_NOT_ALLOWED`, `DEVICE_NOT_ENROLLED`, `FORBIDDEN`, `NOT_FOUND`, `METHOD_NOT_ALLOWED`.

---

## Checks

```bash
npm run typecheck     # tsc --noEmit
npm run lint          # expo lint
npx expo-doctor       # dependency and config diagnostics
```
