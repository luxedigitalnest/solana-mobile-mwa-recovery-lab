# Solana Mobile MWA Recovery Lab

An independent mobile-first offline diagnostic simulator for developers using Solana Mobile Wallet Adapter. Select a request stage and known error code; receive a conservative recovery plan. No private keys, auth-token values, wallet signatures, telemetry or network access. The prototype is NOT an Android APK, not a dApp Store listing and not a live MWA session.

## Run
Open `index.html` locally in a mobile/desktop browser. Run `node test.mjs` with Node.js 22+ (17 deterministic logic tests passed before publication). The HTML embeds the same planner as the exported module.

## Next
Build Android-native/Expo dev-build sample with actual MWA integration, test cancellation and reconnect with consent on controlled devnet devices, document version-specific diagnostics and publish accessible examples. No automatic signing or transaction retries. Grant request is separate from the Solana Foundation token-account inventory project.

Source: https://github.com/solana-mobile/mobile-wallet-adapter/blob/main/spec/spec.md (official constants and errors, rephrased recovery guidance). MIT license. No current external user or release claim.
