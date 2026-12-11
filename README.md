# React Native: Self-exclusion check

Checks guests at the door against the self-exclusion list. I put this together in TypeScript for React Native.

Entry capture, one match, and the probe image is deleted straight after the call.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## Getting it running

1. Run `npm install`.
2. Link the `face-recognition-sdk` module. Its README covers the native steps.
3. Start the app with `npx react-native run-android` or `run-ios`.

## Files

- `App.tsx`
- `package.json`

## Notes

Activation is a one-time call per launch. Cache the result instead of activating on every screen.

Feel free to copy any of this into your own project.
