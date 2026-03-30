# Mobile Functional Testing Checklist

## Installation & Launch
- [ ] Fresh install from Play Store/APK/App Store
- [ ] App launch time &lt; 3 seconds
- [ ] Splash screen displays correctly
- [ ] Deep links work (if applicable)

## Authentication
- [ ] Login with valid credentials
- [ ] Login with invalid credentials (error handling)
- [ ] Password reset flow
- [ ] Biometric authentication (if supported)
- [ ] Session timeout handling
- [ ] Logout functionality

## Core Functionality
- [ ] Primary user flows (define per app)
- [ ] Form validation (empty fields, invalid formats)
- [ ] Data persistence (kill app, relaunch)
- [ ] Offline mode behavior

## Navigation & UI
- [ ] Back button behavior
- [ ] System back gesture (Android 10+)
- [ ] Bottom navigation state preservation
- [ ] Screen rotation handling
- [ ] Dark mode / Light mode
- [ ] Different screen sizes (phone/tablet)

## Permissions
- [ ] Camera permission request
- [ ] Location permission request
- [ ] Storage permission request
- [ ] Notification permission (Android 13+)
- [ ] Permission denial handling

## Interruptions
- [ ] Incoming call during active use
- [ ] Notification drawer pull-down
- [ ] Picture-in-picture mode
- [ ] Split-screen mode
- [ ] Low battery notification

## Edge Cases
- [ ] Low memory conditions
- [ ] Airplane mode
- [ ] Weak network (2G simulation)
- [ ] App backgrounded for 30+ minutes
- [ ] Device language change
- [ ] Timezone change
- [ ] Date change (midnight transition)