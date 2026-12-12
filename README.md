# A React Native take on dorm entry check

Opens a residence hall door for enrolled students. Built for React Native in TypeScript.

The reader captures, matches against the resident list, and the controller gets a yes or no.

The face matching runs through the FaceOnLive SDK, so photos never leave your device or server.

## Build and run

1. Run `npm install`.
2. Link the `face-recognition-sdk` module. Its README covers the native steps.
3. Start the app with `npx react-native run-android` or `run-ios`.

## Files

- `App.tsx`
- `package.json`

## Gotchas

Activation is a one-time call per launch. Cache the result instead of activating on every screen.

## Full pipeline

See https://github.com/faceonlive/idv-agent for a ready-made identity-verification agent when a single use case isn't enough.

This is example code, not production. Tune the thresholds before shipping.
