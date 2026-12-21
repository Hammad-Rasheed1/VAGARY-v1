# VAGARY v1

A React Native mobile UI prototype for a grocery price-comparison concept. The intended product helps users discover and compare grocery prices across supermarkets.

## Project status

This repository contains an early-stage UI and navigation prototype, not a completed production grocery comparison service. The account-related screens are front-end demonstrations; live authentication, OTP verification, social sign-in and grocery comparison services are not claimed as implemented.

## What is included

- Splash screen and multi-screen onboarding
- Sign-in and sign-up screen routes
- Forgot-password, OTP and reset-password screen routes
- Stack navigation using React Navigation
- Styled mobile layouts, image assets and gradient buttons
- Android and iOS native project directories

## Tech stack

| Technology | Usage |
| --- | --- |
| React Native 0.75.1 / React 18.3.1 | Cross-platform application and UI |
| JavaScript | Application entry point and screen components |
| React Navigation | Stack navigation |
| React Native Linear Gradient | Gradient UI elements |
| Jest / ESLint | Test and lint commands configured |

Other libraries, including Redux Toolkit, Firebase, Axios, React Query and Google Maps, are declared in package.json; their presence alone does not prove completed feature integrations.

## Repository structure

```text
VAGARY-v1/
  App.js            # Main navigation configuration
  src/pages/        # Application screens
  src/utls/         # Bundled image assets
  android/          # Android native project
  ios/              # iOS native project
  __tests__/        # Test directory
  package.json      # Dependencies and scripts
```

## Local setup

The original project declares Node.js 18+ and Yarn 3.6.4. Set up the native Android or iOS development environment appropriate for React Native 0.75.1 before using these commands.

```bash
git clone https://github.com/Hammad-Rasheed1/VAGARY-v1.git
cd VAGARY-v1
yarn install
yarn start
```

In a separate terminal:

```bash
yarn android
# or, on macOS with the iOS native environment:
yarn ios
```

Available project commands:

```bash
yarn lint
yarn test
```

## Development and release safety

This is a local-development prototype. The Android release build configuration currently uses debug signing; do not publish it as a production release. Configure an approved release signing process, keep credentials outside Git, and verify the native builds before distribution.

## Known limitations and next steps

- Screen assets use repository-relative paths; a full native build still needs verification.
- OTP countdown and resend control are UI demonstrations only; no OTP is actually sent.
- Account screens require integration with a real authentication service and validation before they can be used in production.
- The grocery comparison experience needs implementation and testing.
- Add verified screenshots, a demo recording and additional automated tests as the prototype develops.

The setup and test commands are based on package.json; a successful native build or full application test run has not been verified.

## Author

[Hammad Rasheed](https://github.com/Hammad-Rasheed1) — React Native Developer
