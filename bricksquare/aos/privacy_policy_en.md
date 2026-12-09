# Android App Privacy Policy

Effective date: December 9, 2026

This policy applies to the Brick Square Android app distributed on Google Play.

`Brick Square` (the "App") is operated by `HoneyCube` (the "Operator"). The Operator values user privacy and complies with applicable privacy laws. This Privacy Policy explains what information the App processes, why it is used, and what data may be transmitted to external services.

## Article 1. Purposes of Processing Personal Information

The Operator processes personal information for the following purposes.

1. Saving and restoring game progress
2. Providing game features and operating the service
3. Checking errors, responding to failures, and improving stability
4. Analyzing usage patterns and improving quality
5. Analyzing game balance, missions, achievements, and session flows
6. Reviewing abnormal behavior and operational issues

The Operator processes personal information only within these purposes. If the purposes change, the Operator will take required measures under applicable laws.

## Article 2. Categories of Personal Information Processed

The App may process the following information.

### 1. Identifiers and Session Information

- Analytics user identifier (`brick_id`, using the installation identifier stored on the device in the general app)
- Installation identifier (`install_id`)
- App session identifier
- Play session identifier

### 2. App and Device Environment Information

- Platform information
- App version and build information
- App runtime environment information

### 3. Game Usage Information

- Game start, end, and restore status
- Score, turn count, cleared line count, and maximum combo
- Mission success and failure counts
- Achievement completion or level-up information
- Checkpoints and progress state
- Buff application state
- Progress information for specific modes such as Daily Puzzle
- Event information generated while using the game, including settings screen, achievements screen, block collection, and tip displays

When detailed recording is enabled, the app records block selection, rotation and placement, cells placed or cleared, the board and score for each turn, item effects, and when play is saved, resumed or ended. We use these records to balance the game and reproduce errors.

### 4. Error and Diagnostic Information

- Error type
- Error message
- Exception information
- Stack trace
- Technical diagnostic information used to check App stability and behavior

### 5. Local Storage Information

- Privacy processing consent status
- Settings such as sound and vibration
- Saved game sessions and progress state

### 6. Advertising data

When ads are enabled in the Android app, the Google Mobile Ads SDK automatically collects the following data and shares it with Google.

- Approximate location: Google can estimate your general location from your device’s IP address.
- App interactions: app launches, taps and video ad views.
- Crash logs and diagnostics: errors, app startup time, hangs and energy use.
- Device or other IDs: the Android advertising ID, app set ID and, where applicable, identifiers associated with accounts signed in on the device.

## Article 3. Processing Methods and Collection Timing

The App processes personal information in the following ways.

1. Processing information automatically generated while the user launches and plays the App
2. Locally storing the user's game progress and settings on the user's device
3. Transmitting data to external analytics and operations services after user consent

The App asks for consent to process personal information on first launch. Before consent, the App does not transmit data to external analytics or operations services.

## Article 4. Processing and Retention Period

The Operator retains and uses personal information only as necessary to fulfill the collection purposes.

1. Local storage information may be deleted when the user deletes the App or clears App data.
2. Analytics and error information transmitted to PostHog and Supabase may be retained for `12 months` according to service operation policies and applicable laws, then deleted or anonymized.
3. If separate retention is required by applicable laws, information is retained for the period required by those laws.

## Article 5. Use of External Services

The Operator uses the following external services to operate the App smoothly.

### 1. PostHog

- Purpose: product analytics, usability analytics, error tracking
- Processed items: identifiers, session information, app and device environment information, game usage events, error and diagnostic information

### 2. Supabase

- Purpose: uploading game analytics sessions and events, processing operational data, reproducing errors reported to customer support and improving gameplay quality
- Processed items: identifiers, session metadata, game progress statistics, checkpoints, event information

The app sends detailed records to Supabase with a randomly generated installation ID for gameplay analysis, visit and play IDs, event sequence numbers and times, and an Android platform label. The installation ID is separate from the advertising ID and is stored as a hash on the server. The device queues up to 256 pending records and removes them from the queue on acknowledgement. Records aged seven days or more are excluded from transmission and deleted at the next cleanup.

### 3. Google AdMob

To serve interstitial and rewarded ads, the app sends the advertising data listed in Article 2 to Google over an encrypted connection. Google uses it to select and display ads, measure impressions, clicks and views, analyze performance and detect invalid traffic and ad fraud.

Google may process advertising data abroad. Retention periods depend on the type of data and its purpose.

[How Google uses data from partner apps](https://policies.google.com/technologies/partner-sites?hl=en) · [Google’s data retention policy](https://policies.google.com/technologies/retention?hl=en)

The Operator processes personal information only within the scope permitted by applicable laws or the user's consent. If the scope of external service use changes, the Operator will provide notice through this Policy.

## Article 6. Overseas Transfer of Personal Information

External services linked to the App may operate through overseas infrastructure. The current primary Supabase region is Singapore. PostHog is accessed through a separate collection address, and information may be processed in the United States and other operating regions of external service providers.

- Transferred items: identifiers, session information, app and device environment information, game usage events, error and diagnostic information
- Purpose of transfer: product analytics, error tracking, service operation, and quality improvement
- Countries of transfer: Singapore (primary Supabase region), United States and other operating regions of external service providers

When overseas transfer occurs, the Operator will provide required notices and safeguards according to applicable laws and service operation policies.

## Article 7. Consent and Service Use

The App asks for notice and consent related to personal information processing on first launch.

1. External analytics and operations processing starts only after the user consents.
2. If the user does not consent, use of the App is restricted, and the App may currently close after consent is rejected.
3. Local settings related to consent status may be stored on the user's device.

After you consent to the app’s data processing, the app checks your Google ad consent status. It displays a consent form when required and requests ads only when permitted.

After updating, users who accepted the previous Android policy are asked to accept the revised policy. The app starts recording and sending turn details only after this consent.

## Article 8. Destruction Procedures and Methods

When personal information is no longer necessary, the Operator deletes or destroys it without delay.

1. Electronic files are deleted in a way that makes recovery or reproduction difficult.
2. Local storage information may be removed when the App is deleted or App data is cleared.
3. Information stored in external services may be deleted or anonymized according to the relevant service operation policies and applicable laws.

## Article 9. User Rights and How to Exercise Them

Users may exercise the following rights regarding personal information.

1. View the Privacy Policy
2. Make inquiries about personal information processing
3. Delete local storage information by deleting the App or clearing App data
4. Make inquiries or objections related to consent

Privacy inquiries may be submitted through the contact below.

- Operator: `Injae Shin`
- Contact email: `honeycube.kr@gmail.com`

After confirming a user's request, the Operator will review necessary measures according to applicable laws and the scope of service operation.

When Ad privacy options appears in the game settings, you can use it to review and change your choices. You can also reset or delete the advertising ID in Android settings. Other data, such as your IP address, may still be processed to serve ads.

## Article 10. Measures to Secure Personal Information

The Operator applies the following measures to protect personal information.

1. Reasonable technical safeguards, including transmission protection
2. Access permission management and minimum necessary operational access control
3. Operational procedures for error response and security checks

## Article 11. Changes to this Privacy Policy

This Privacy Policy applies from the effective date. If applicable laws, service features, linked services, or operation policies change, this Policy may be revised. Changes will be announced through in-App notices or the distribution page.
