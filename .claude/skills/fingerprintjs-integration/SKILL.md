---
name: fingerprintjs-integration
description: Integrate, configure, maintain, debug, and use the official open-source FingerprintJS library in Calorise without changing Puter authentication or storage behavior.
---

# FingerprintJS Integration

Use this skill only when the user asks to integrate or work with the official open-source `@fingerprintjs/fingerprintjs` package in Calorise.

## Scope and project architecture

- Keep the existing React 19 shell, Vite 7 build, `public/legacy.html` markup, and imperative `app.js` controller.
- Prefer a single browser-side module for FingerprintJS initialization and access.
- Do not add React context, a new router, a second controller, or a parallel authentication system.
- Do not change Puter.js authentication, Puter KV keys, filesystem paths, or account-scoped storage.
- Do not implement FingerprintJS in the application unless the user explicitly asks for implementation. This skill describes a future integration.
- Never use a fingerprint as proof of identity or as a substitute for Puter authentication.

## Installation and version management

Install the official npm package:

```bash
npm install @fingerprintjs/fingerprintjs
```

- Commit the package and lockfile changes through the existing npm workflow.
- Keep the installed version explicit in `package.json` and use `npm install`/`npm update` rather than editing `node_modules`.
- Prefer a compatible version range, but do not silently upgrade across a major version.
- Read the package's version policy and migration guide before changing majors.
- Do not clone the FingerprintJS repository into the app.
- Do not load a CDN script when npm bundling is available. CDN loading is only appropriate for a separately approved, non-bundled integration.
- Avoid adding a second browser fingerprinting package.

## Initialization

Initialize once and retain the promise:

```js
import FingerprintJS from "@fingerprintjs/fingerprintjs";

let fingerprintPromise;

function getFingerprintAgent() {
  if (!fingerprintPromise) {
    fingerprintPromise = FingerprintJS.load({
      monitoring: false,
    });
  }
  return fingerprintPromise;
}
```

When a fingerprint is actually needed:

```js
async function getVisitorFingerprint() {
  try {
    const agent = await getFingerprintAgent();
    return await agent.get();
  } catch (error) {
    console.error("Fingerprint generation failed.", error);
    return null;
  }
}
```

- Call `FingerprintJS.load()` once per page lifecycle.
- Use `agent.get()` only when the value is needed; loading and generating are separate asynchronous operations.
- Await both promises. Do not create a new agent for every call.
- Use `monitoring: false` for the npm package to disable optional usage-monitoring requests.
- The CDN build has monitoring disabled by default, but npm usage should set it explicitly.
- Do not enable `debug: true` in production unless temporarily investigating a specific problem.
- If the library is blocked by a browser extension, privacy setting, CSP, or network policy, handle that as a graceful failure rather than changing Puter authentication.

## Result data

`agent.get()` returns:

```ts
{
  visitorId: string,
  confidence: {
    score: number,
    comment?: string
  },
  components: {
    [componentName: string]:
      { value: unknown, duration: number } |
      { error: unknown, duration: number }
  },
  version: string
}
```

Use the fields as follows:

- `visitorId`: a browser-derived identifier, not a verified person or account.
- `confidence.score`: a number from 0 to 1 indicating algorithm confidence.
- `confidence.comment`: optional human-readable context for the score.
- `components`: component-level collection results.
- A successful component has `value` and `duration`.
- A failed component has `error` and `duration`.
- `version`: the fingerprint algorithm/library version.

For debugging, inspect only the components needed for the current issue. Avoid logging complete browser component data, full identities, credentials, or private profile values.

## Privacy, security, and consent

- Treat `visitorId` as a probabilistic browser signal, not a real-world identity.
- Never use fingerprint matching as authentication or authorization.
- Never use it to bypass Puter sign-in, determine account ownership, or replace account-scoped storage checks.
- Do not collect unnecessary sensitive browser information.
- Do not persist raw component values unless a documented, approved use requires it.
- Prefer storing only a short-lived or purpose-specific result if the product requirement genuinely needs it.
- Respect applicable privacy laws, consent requirements, user notice, and browser-extension expectations.
- Explain that fingerprints can change, collide, be spoofed, or fail in privacy-focused browsers.
- Do not claim that open-source FingerprintJS provides the accuracy or server-side validation of Fingerprint Identification.
- Never expose private credentials or API keys in code, logs, or documentation.

## Calorise integration guidelines

When implementation is later requested:

1. Add `@fingerprintjs/fingerprintjs` to `package.json` and the npm lockfile.
2. Create a small browser-side helper in the existing JavaScript architecture.
3. Initialize through `FingerprintJS.load({ monitoring: false })`.
4. Retrieve `agent.get()` only when the approved feature needs it.
5. Keep the result in module-level state or a narrowly scoped helper, not a second global store.
6. Surface failures with the project's existing readable error conventions.
7. Preserve Puter authentication, route guards, KV/FS behavior, and existing account-scoped keys.
8. Keep the integration optional and non-blocking when the feature does not require fingerprinting.

For a future `app.js` integration, keep initialization near existing browser capability setup and expose only a small helper. Do not add a React component for this library unless React owns the feature and the existing architecture is explicitly changed.

## Error handling and fallback

Use a clear, non-blocking fallback:

```js
async function getOptionalVisitorFingerprint() {
  try {
    const agent = await getFingerprintAgent();
    const result = await agent.get();
    return result;
  } catch (error) {
    console.warn("Optional fingerprint unavailable.", error);
    return null;
  }
}
```

Handle these cases:

- **Blocked script or module:** report that browser privacy settings, extensions, CSP, or network policy prevented loading.
- **Unsupported browser:** continue without fingerprinting and explain that the feature is unavailable.
- **Generation failure:** return `null` or a documented fallback; do not fake a visitor ID.
- **Partial component errors:** preserve the result, but inspect `components` for failed components before relying on the identifier.
- **Low confidence:** avoid strong conclusions; consider a fallback or a documented retry.
- **Request cancellation or sign-out:** do not send the result into a new account or storage context.

Never silently replace a failed fingerprint with a hardcoded or fabricated value.

## Troubleshooting

- **Module cannot be imported:** verify `npm install @fingerprintjs/fingerprintjs`, restart Vite, and check the package lockfile.
- **`FingerprintJS.load()` rejects:** check CSP, blocked scripts, extension interference, unsupported browser APIs, and browser console errors.
- **`agent.get()` rejects:** check browser compatibility, privacy settings, and component errors; retry only when appropriate.
- **Unexpected visitor ID changes:** check browser updates, privacy mode, extension behavior, algorithm/version changes, and the confidence score.
- **Production monitoring requests:** confirm `monitoring: false` is passed to `load()`.
- **Build or bundle failure:** verify the package is imported as an ES module and is not duplicated by a CDN script.
- **Fingerprint seems too stable or unstable:** remember that open-source fingerprints are probabilistic and can collide, change, or be spoofed.

## Verification for future implementation

When implementation is explicitly requested, verify:

- `npm run build`
- `git diff --check`
- Fingerprint loading and generation in supported browsers
- Blocked-script and unsupported-browser fallback behavior
- No Puter authentication or storage regressions
- No private component values or credentials in console output
- No unnecessary network requests from monitoring
- Behavior in light/dark themes and mobile/desktop layouts only if the UI changes

## Official references

- Repository: <https://github.com/fingerprintjs/fingerprintjs>
- Documentation: <https://github.com/fingerprintjs/fingerprintjs>
- npm package: `@fingerprintjs/fingerprintjs`
