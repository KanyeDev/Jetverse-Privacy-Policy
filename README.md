# Privacy Policy for JetVerse

**Effective Date:** December 22, 2026
**Last Updated:** December 22, 2026

## Introduction

Welcome to JetVerse, a military-grade aviation educational platform with an immersive learning experience. This Privacy Policy explains how we collect, use, store, and protect your personal information when you use our mobile application ("App"). By using JetVerse, you agree to the collection and use of information in accordance with this policy.

Futureverse Technologies Ltd ("we," "us," or "our") is committed to protecting your privacy and ensuring transparency about our data practices. This policy applies to all users of the JetVerse application.

---

## 1. Information We Collect

### 1.1 Account Information

When you create an account with JetVerse, we collect the following information depending on your chosen authentication method:

#### Email and Password Authentication
- **Email address**: Used for account identification, authentication, and communication
- **Password**: Securely hashed and encrypted using industry-standard algorithms (never stored in plain text)
- **Display name**: Used to personalize your experience within the app
- **Email verification status**: To ensure account security

#### Google Sign-In
When you choose to sign in with Google, we collect:
- **Google User ID**: Unique identifier from your Google account
- **Email address**: From your Google account
- **Display name**: From your Google profile
- **Profile picture URL**: If available and authorized

#### Facebook Login
When you choose to sign in with Facebook, we collect:
- **Facebook User ID**: Unique identifier from your Facebook account
- **Email address**: From your Facebook account (if authorized)
- **Display name**: From your Facebook profile
- **Profile picture URL**: If available and authorized

#### Apple Sign In
When you choose to sign in with Apple, we collect:
- **Apple User ID**: Unique identifier from your Apple account
- **Email address**: From your Apple account or anonymized email provided by Apple
- **Display name**: From your Apple account (if authorized)

### 1.2 Profile Information

After account creation, you may provide additional profile information:
- **Full name**: For personalization
- **Country**: To provide localized content and country-specific aviation information
- **Profile avatar/picture**: To customize your profile
- **Onboarding questionnaire responses**: Including aviation interests, learning goals, and experience level
- **User preferences**: Language settings, notification preferences, theme preferences

### 1.3 Device Information

To provide optimal service and security, we automatically collect:
- **Device identifiers**: Unique device ID for session management
- **FCM (Firebase Cloud Messaging) token**: For push notifications
- **Device type and model**: For compatibility and optimization
- **Operating system version**: To ensure app compatibility
- **App version**: For feature availability and bug tracking
- **Login activity**: Including login timestamps, device information, IP addresses, and location data (city/country level)
- **Session information**: To manage active sessions and security
- **Advertising identifiers and ad data**: The advertising ID on your device (where available and permitted), IP address, and information about the ads you view or interact with. This data is collected by Google AdMob when the app loads or shows an ad (see Section 4.7)

### 1.4 Usage Data and Analytics

To improve our app and understand user behavior, we collect:
- **Screen views and navigation paths**: To understand feature usage
- **Feature usage statistics**: Which features you use and how often
- **Learning progress metrics**: Quiz completion, lesson progress, mission achievements
- **Performance metrics**: App loading times, response times, network latency
- **Error and crash reports**: To identify and fix technical issues
- **Search queries**: Within the app to improve search functionality
- **User interactions**: Button clicks, scroll behavior, time spent on screens

### 1.5 Learning and Progress Data

As an educational platform, we track your learning journey:
- **Jet Academy progress**: Completed missions, lessons, and operations
- **Quiz results**: Scores, accuracy percentages, time taken
- **Achievement unlocks**: Badges, ranks, and milestones earned
- **XP (Experience Points)**: Total earned and progression history
- **Rank progression**: Current rank and rank history
- **Streak data**: Daily learning streaks and consistency metrics
- **Lesson bookmarks**: Saved content and favorites
- **Mission completion history**: Timestamps and performance metrics

### 1.6 User-Generated Content

Content you create or share within the app:
- **AI chat messages**: Conversations with Raven AI assistant (processed using Firebase Vertex AI)
- **Feedback submissions**: App feedback, bug reports, feature requests
- **Uploaded images**: Profile pictures, attachment to AI conversations
- **Audio recordings**: If using voice features with Raven AI
- **Exported data**: When you export your learning progress

### 1.7 Location Data

We collect approximate location data (city/country level) for:
- **Country-specific content**: Aviation regulations and doctrine by country
- **Login security**: To detect suspicious login attempts from unusual locations
- **Analytics**: To understand our user base distribution

**Note:** We do not collect precise GPS location data. All location information is at city or country level only.

---

## 2. How We Use Your Information

We use the collected information for the following purposes:

### 2.1 Account Management and Authentication
- Create and manage your JetVerse account
- Authenticate your identity when you log in
- Maintain your profile and preferences
- Enable password reset and account recovery
- Manage session security and detect unauthorized access

### 2.2 App Functionality and Features
- Provide personalized educational content
- Track and display your learning progress
- Award achievements, badges, and ranks
- Enable leaderboard features
- Facilitate AI-powered learning assistance through Raven AI
- Compare aircraft and military jets
- Deliver mission-based learning experiences

### 2.3 Communication
- Send push notifications about:
  - Learning reminders and streak maintenance
  - New content availability
  - Achievement unlocks and rank promotions
  - App updates and new features
  - Security alerts
- Respond to your support requests and feedback
- Send important account and security notifications

### 2.4 Analytics and Improvement
- Analyze app usage patterns to improve user experience
- Identify and fix bugs and technical issues
- Monitor app performance and optimize loading times
- Understand which features are most valuable to users
- Conduct A/B testing for new features
- Make data-driven decisions about app development

### 2.5 Advertising
- Show ads in the free version of the app, including optional video ads you can watch to earn in-app rewards
- Confirm that an ad was watched so that we can give you the reward
- Measure ad performance and prevent ad fraud

### 2.6 Security and Fraud Prevention
- Detect and prevent unauthorized access
- Monitor for suspicious activity
- Enforce our Terms of Service
- Protect against malicious or harmful activities
- Maintain data integrity and security

### 2.7 Legal Compliance
- Comply with applicable laws and regulations
- Respond to legal requests and prevent harm
- Enforce our legal rights and policies

---

## 3. Data Storage and Security

### 3.1 Where Your Data is Stored

All user data is stored securely using **Google Firebase** infrastructure:

#### Firebase Services Used
- **Firebase Authentication**: Manages user accounts and authentication tokens
- **Cloud Firestore**: Stores user profiles, learning progress, achievements, and app data
- **Firebase Cloud Messaging (FCM)**: Delivers push notifications
- **Firebase Analytics**: Tracks anonymized usage statistics
- **Firebase Crashlytics**: Monitors app stability and errors
- **Firebase Storage**: Stores user-uploaded images and files
- **Firebase Vertex AI**: Powers the Raven AI assistant

#### Data Residency
- Data is stored in Google's secure data centers
- Firebase infrastructure complies with international data protection standards
- Data is replicated across multiple geographic regions for reliability

#### Environment Isolation
We maintain separate data environments for security:
- **Production**: Live user data
- **Staging**: Pre-release testing data (isolated from production)
- **Development**: Development and testing data (isolated from production and staging)

All production data includes appropriate environment prefixes to ensure complete isolation.

### 3.2 Security Measures

We implement industry-standard security practices to protect your data:

#### Encryption
- **In-Transit Encryption**: All data transmitted between your device and our servers uses TLS/SSL encryption
- **At-Rest Encryption**: Sensitive data stored on your device uses AES-256 encryption
- **Password Hashing**: Passwords are hashed using bcrypt with salt before storage
- **Secure Storage**: Authentication tokens and sensitive data use platform-specific secure storage (Keychain on iOS, Keystore on Android)

#### Access Controls
- Role-based access control for administrative functions
- Multi-factor authentication for administrative access
- Regular security audits and vulnerability assessments
- Secure API authentication with token-based systems

#### Data Protection
- Automatic session timeout after inactivity
- Device-specific session management
- Ability to revoke access from specific devices
- Regular automated backups with encryption
- Data validation and sanitization to prevent injection attacks

#### Monitoring
- Real-time error and crash monitoring via Sentry and Firebase Crashlytics
- Security event logging and monitoring
- Automated alerts for suspicious activities

### 3.3 Data Retention

We retain your data for different periods based on the type of information:

- **Account Data**: Retained while your account is active and for 30 days after account deletion
- **Learning Progress**: Retained while your account is active and for 90 days after account deletion (for recovery purposes)
- **Analytics Data**: Anonymized and retained for up to 26 months
- **Crash Reports**: Retained for 90 days
- **Login Activity**: Retained for 90 days
- **Backup Data**: Retained for 30 days

After the retention period, data is permanently deleted from our systems and backups.

---

## 4. Third-Party Services

JetVerse integrates with the following third-party services that may collect and process your data:

### 4.1 Firebase (Google)

**Services Used:**
- Firebase Authentication
- Cloud Firestore
- Firebase Analytics
- Firebase Crashlytics
- Firebase Cloud Messaging
- Firebase Storage
- Firebase Remote Config
- Firebase Vertex AI

**Data Collected:** As described in Section 1

**Privacy Policy:** https://firebase.google.com/support/privacy

**Purpose:** Core app functionality, authentication, data storage, analytics, and AI features

### 4.2 Google Sign-In

**Data Collected:** Google User ID, email, display name, profile picture

**Privacy Policy:** https://policies.google.com/privacy

**Purpose:** Third-party authentication

### 4.3 Facebook Login

**Data Collected:** Facebook User ID, email, display name, profile picture

**Privacy Policy:** https://www.facebook.com/privacy/policy

**Purpose:** Third-party authentication

### 4.4 Apple Sign In

**Data Collected:** Apple User ID, email (or anonymized email), display name

**Privacy Policy:** https://www.apple.com/legal/privacy/

**Purpose:** Third-party authentication

### 4.5 Sentry

**Data Collected:** Error logs, crash reports, device information, app state

**Privacy Policy:** https://sentry.io/privacy/

**Purpose:** Error tracking and crash reporting for app stability

### 4.6 Google Fonts

**Data Collected:** IP address (automatically collected when loading fonts)

**Privacy Policy:** https://policies.google.com/privacy

**Purpose:** Display custom fonts in the app

### 4.7 Google AdMob (Advertising)

**Data Collected:** Advertising ID (where available and permitted), IP address (which may be used to estimate your general location), device information, app interactions, ad views and clicks, and diagnostic data

**Privacy Policy:** https://policies.google.com/privacy

**How Google Uses This Data:** https://policies.google.com/technologies/partner-sites

**Purpose:** Showing ads, giving rewards for watching ads, measuring ad performance, and preventing fraud. Google may use this data to show personalized ads, depending on your device settings, your choices, and where you live.

**Important Note:** We do not give your name, email address, learning progress, or AI conversations to advertisers. Google AdMob collects the data listed in Section 4.7 to provide ads in the app. Other third-party services are used to provide and improve app functionality.

---

## 5. Data Sharing and Disclosure

### 5.1 We Do NOT Sell Your Data

We do not sell your personal information for money. Google AdMob collects certain device and advertising data to show ads in the app, as described in Section 4.7. Some privacy laws may treat this as "sharing" data for advertising. Section 6.4 explains how to limit it.

### 5.2 Limited Data Sharing

We may share your information only in the following circumstances:

#### With Service Providers
We share data with trusted service providers who assist us in operating the app:
- Cloud hosting providers (Firebase/Google Cloud)
- Analytics providers
- Advertising providers (Google AdMob)
- Error tracking services
- Customer support tools

These providers are contractually obligated to protect your data and use it only for the services they provide to us.

#### Aggregated and Anonymized Data
We may share aggregated, anonymized data that cannot identify individual users:
- Usage statistics and trends
- Performance metrics
- Feature adoption rates

This data is used for research, business analysis, and improving our services.

#### Legal Compliance
We may disclose your information if required by law or in response to:
- Valid legal processes (court orders, subpoenas)
- Government or regulatory requests
- Enforcement of our Terms of Service
- Protection of our rights, property, or safety
- Protection of user safety and prevention of fraud

#### Business Transfers
In the event of a merger, acquisition, or sale of assets, your information may be transferred to the acquiring entity. We will notify you of any such change and provide options regarding your data.

### 5.3 Your Consent

We will not share your personal information in ways not described in this policy without your explicit consent.

---

## 6. Your Rights and Choices

You have the following rights regarding your personal data:

### 6.1 Access Your Data

You can access your personal information at any time through:
- **Profile Settings**: View and update profile information
- **Account Settings**: Review account details
- **Data Export**: Export your learning progress and data in CSV, Excel, or PDF format

### 6.2 Update Your Information

You can update your information through:
- Profile editing features
- Account settings
- Contacting our support team for assistance

### 6.3 Delete Your Data

You have the right to delete your data:

#### Account Deletion
- Navigate to Settings → Account → Delete Account
- This will permanently delete your account and associated data
- Some data may be retained for up to 30 days for recovery purposes
- After 30 days, all data is permanently deleted and cannot be recovered

#### Selective Data Deletion
- Clear learning progress
- Delete specific chat conversations with Raven AI
- Remove uploaded images and files
- Clear login activity history

### 6.4 Opt-Out of Communications

You can control communications:

#### Push Notifications
- Disable push notifications in app settings
- Manage notification preferences by type
- Disable at device level in system settings

#### Analytics
- Opt-out of analytics collection in app settings
- Note: This does not affect core functionality but may limit personalization

#### Personalized Ads
- **Android:** Open Settings and search for "Ads" to delete or reset your advertising ID
- **iPhone and iPad:** Go to Settings → Privacy & Security → Tracking to control whether apps can ask to track you
- **Google account:** Manage your ad settings at https://myadcenter.google.com
- Note: You may still see ads, but they may be less relevant to you

#### Email Communications
- Unsubscribe from marketing emails via link in emails
- Note: You will still receive essential account and security emails

### 6.5 Data Portability

You can export your data in machine-readable formats:
- Learning progress and achievements
- Quiz results and scores
- Profile information
- Mission completion history

### 6.6 Withdraw Consent

You can withdraw consent for data processing at any time:
- Disable specific features that require data collection
- Delete your account to withdraw all consent
- Contact us to discuss specific data processing concerns

### 6.7 Lodge a Complaint

If you believe your data rights have been violated, you can:
- Contact our privacy team at privacy@jetverse.com
- Lodge a complaint with your local data protection authority

---

## 7. Children's Privacy

### 7.1 Age Requirements

JetVerse is designed for general audiences interested in aviation education. We comply with children's privacy laws:

- **General Users**: 13 years or older
- **EU Users**: 16 years or older (in compliance with GDPR)
- **Users under age requirement**: Must have parental consent

### 7.2 Parental Consent

If you are under the age requirement in your jurisdiction:
- You must have your parent or guardian's permission to use JetVerse
- Parents/guardians can contact us to review, modify, or delete their child's information
- We may implement additional verification measures for youth accounts

### 7.3 No Intentional Collection from Young Children

We do not knowingly collect personal information from children under 13 (or 16 in the EU) without parental consent. If we discover we have collected such data:
- We will delete the information immediately
- We will terminate the account
- Parents can contact us at privacy@jetverse.com to report concerns

### 7.4 Educational Context

As an educational platform, we take extra care with younger users:
- Educational content is appropriate for teen and adult learners
- The free version of the app shows ads. Parents and guardians can limit personalized ads on a child's device using the steps in Section 6.4
- Enhanced privacy protections for younger users
- Parental controls available upon request

---

## 8. International Data Transfers

### 8.1 Global Service

JetVerse is available worldwide, and your data may be transferred to and processed in countries other than your own:

- Data is primarily stored in Google Firebase data centers globally
- We ensure appropriate safeguards for international transfers
- Transfers comply with applicable data protection laws (GDPR, CCPA, etc.)

### 8.2 Data Protection Frameworks

We rely on the following mechanisms for international transfers:
- Standard Contractual Clauses (SCCs) approved by relevant authorities
- Firebase/Google Cloud's compliance certifications
- Adequate data protection measures as required by law

### 8.3 Your Location Rights

Depending on your location, you may have specific rights:
- **EU/EEA Users**: Rights under GDPR including data portability, erasure, and restriction of processing
- **California Users**: Rights under CCPA including right to know, delete, and opt-out
- **UK Users**: Rights under UK GDPR
- **Other Jurisdictions**: Rights as provided by local privacy laws

---

## 9. Cookies and Tracking Technologies

### 9.1 Technologies Used

JetVerse uses the following technologies:

#### Local Storage
- **Secure Storage**: For authentication tokens and sensitive data
- **Shared Preferences**: For app settings and preferences
- **Hive Database**: For offline caching and performance optimization

#### Analytics Identifiers
- **Firebase Analytics ID**: Anonymous identifier for analytics
- **App Instance ID**: To track app installations (anonymized)
- **Session IDs**: To track user sessions

#### Advertising IDs
- Google AdMob may use your device's advertising ID to show and measure ads and to prevent ad fraud, where your device settings and choices allow it. See Sections 4.7 and 6.4

### 9.2 Purpose of Technologies

These technologies are used to:
- Maintain your login session
- Remember your preferences and settings
- Enable offline functionality
- Improve app performance through caching
- Provide analytics for app improvement
- Deliver personalized learning experiences

### 9.3 Managing Technologies

You can control these technologies:
- Clear app cache and data in device settings
- Reset advertising ID in device privacy settings
- Disable analytics in app settings
- Log out to clear session data

---

## 10. Security Breach Notification

### 10.1 Our Commitment

We take data security seriously and have measures in place to prevent breaches. However, no system is 100% secure.

### 10.2 In Case of a Breach

If a data breach occurs that affects your personal information:
- We will notify affected users within 72 hours of discovering the breach
- We will notify relevant regulatory authorities as required by law
- We will provide details about:
  - What data was affected
  - What we are doing to address the breach
  - Steps you can take to protect yourself
- We will offer appropriate remediation assistance

### 10.3 Reporting Security Issues

If you discover a security vulnerability:
- Report it immediately to security@jetverse.com
- Do not exploit the vulnerability
- We will investigate and respond promptly
- We appreciate responsible disclosure

---

## 11. Changes to This Privacy Policy

### 11.1 Updates

We may update this Privacy Policy from time to time to reflect:
- Changes in our data practices
- New features or services
- Legal or regulatory requirements
- User feedback and best practices

### 11.2 Notification of Changes

When we make significant changes:
- We will update the "Last Updated" date at the top of this policy
- We will notify you via:
  - In-app notification
  - Push notification
  - Email (for material changes)
- You will be asked to review and accept the new policy
- Continued use of the app after changes constitutes acceptance

### 11.3 Material Changes

For material changes that significantly affect your rights:
- We will provide at least 30 days' notice
- You will have the option to:
  - Accept the new terms and continue using the app
  - Decline and delete your account with data export option

### 11.4 Version History

You can request previous versions of this Privacy Policy by contacting privacy@jetverse.com.

---

## 12. Additional Information

### 12.1 California Privacy Rights (CCPA)

If you are a California resident, you have additional rights:

#### Right to Know
- What personal information we collect
- How we use your personal information
- Whether we share your personal information and with whom

#### Right to Delete
- Request deletion of your personal information
- Subject to certain exceptions required by law

#### Right to Opt-Out
- We do not sell personal information for money
- You can limit the use of your data for personalized advertising as described in Section 6.4
- You can opt-out of analytics as described in Section 6

#### Right to Non-Discrimination
- We will not discriminate against you for exercising your privacy rights

To exercise these rights, contact us at privacy@jetverse.com or use the in-app data management tools.

### 12.2 European Privacy Rights (GDPR)

If you are in the EU/EEA, you have rights under GDPR:

#### Legal Basis for Processing
We process your data based on:
- **Consent**: For optional features and marketing
- **Contract**: To provide the app services you signed up for
- **Legitimate Interest**: For analytics, security, and app improvement
- **Legal Obligation**: To comply with laws

#### Your GDPR Rights
- Right to access your data
- Right to rectification of incorrect data
- Right to erasure ("right to be forgotten")
- Right to restrict processing
- Right to data portability
- Right to object to processing
- Rights related to automated decision-making

To exercise these rights, contact our Data Protection Officer at dpo@jetverse.com.

### 12.3 Do Not Track Signals

Our app does not currently respond to "Do Not Track" signals from browsers or devices, as there is no industry standard for handling such signals. However, you can opt-out of analytics as described in Section 6.

### 12.4 Third-Party Links

JetVerse may contain links to external websites or content:
- We are not responsible for the privacy practices of third-party sites
- We encourage you to review their privacy policies
- External links are provided for convenience only

---

## 13. Contact Us

### 13.1 Privacy Questions

If you have questions, concerns, or requests regarding this Privacy Policy or our data practices, please contact us:

**Email:** privacy@jetverse.com
**Data Protection Officer:** dpo@jetverse.com
**Security Issues:** security@jetverse.com
**General Support:** support@jetverse.com

### 13.2 Response Time

We strive to respond to all privacy inquiries within:
- **Urgent security matters**: 24 hours
- **Data access/deletion requests**: 30 days
- **General privacy questions**: 7 business days

### 13.3 Language

This Privacy Policy is provided in English. If there is any conflict between the English version and a translated version, the English version will prevail.

---

## 14. Consent and Acceptance

By creating an account and using JetVerse, you acknowledge that:

1. You have read and understood this Privacy Policy
2. You consent to the collection, use, and storage of your information as described
3. You understand your rights and how to exercise them
4. You are at least 13 years old (or 16 in the EU) or have parental consent
5. You agree to receive communications as described in this policy

If you do not agree with this Privacy Policy, please do not use JetVerse and contact us to delete any existing account.

---

## 15. Glossary of Terms

- **Personal Information**: Information that identifies or can be used to identify an individual user
- **Anonymized Data**: Data that has been processed to remove identifying information
- **Firebase**: Google's mobile and web application development platform
- **FCM Token**: Firebase Cloud Messaging token used for push notifications
- **Encryption**: The process of encoding data to prevent unauthorized access
- **GDPR**: General Data Protection Regulation (EU privacy law)
- **CCPA**: California Consumer Privacy Act
- **Data Controller**: The entity that determines the purposes and means of processing personal data
- **Data Processor**: The entity that processes data on behalf of the data controller

---

**Thank you for trusting JetVerse with your aviation education journey. Your privacy and security are our top priorities.**

---

**Document Version:** 1.1
**Effective Date:** December 22, 2026
**Last Updated:** December 22, 2026
