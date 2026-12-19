---
name: submitting-android
description: Google Play Console submission requirements, testing tracks, and policy compliance reference (updated for the Oct 29, 2026 Play policy update). Use when preparing Android apps for the Play Store, checking permissions against Play policy, understanding review timelines and deadlines, or configuring in-app products and subscriptions.
---

# Google Play Console Submission Reference

> **Last policy sync: Oct 30, 2026** (Play policy announcement of Oct 29, 2026). For full detail on every new/updated policy, deadlines and the pre-submission checklist, read `references/play-policy-2026.md`. Re-verify dates on the [Policy Deadlines page](https://support.google.com/googleplay/android-developer/table/12921780) before each release.

> **More references:** `references/store-art-and-icons.md` (icon, feature graphic, adaptive-icon safe zone) and `references/game-engine-release-builds.md` (Unity/engine AAB, upload key in the OS keychain, symbols, stripping test hooks, Data safety for offline kids' apps).

## Upcoming Deadlines (at a glance)

| Date | What |
|------|------|
| Nov 1, 2026 | Target API 36 extension window ends |
| Nov 2026 → Feb 1, 2027 | Declare **trader status** in Play Console (all accounts) |
| ~Nov 28, 2026 | 30-day window for Oct 29 policies (Local Network, Manage Contacts, AppFunctions, eligibility-discount subscriptions) |
| Dec 1, 2026 | **Japan payments authorization** or payouts held globally |
| Jan 27, 2027 | Location minimum-scope + location button + fine-location declaration; READ_CONTACTS via Contact Picker (API 37+); phone-call verification removed from READ_CALL_LOG; Geofencing removed from FGS use cases |
| Feb 1, 2027 | 16 KB page size for updates (API 35+ with native code) |
| Feb 2027 | Memory thresholds + ≥25% code optimization (R8) |
| Apr 2027 | Zero-tap sign-in restoration; Apr 14 AppFunctions enforcement |
| Aug 25, 2027 | Local Network / Manage Contacts declarations enforced |

## Plugin Tools

Validate your store assets before submission:

```bash
# Check Android assets (icon, feature graphic, screenshots)
cd /path/to/expo-toolkit && npm run validate-assets -- --android

# Or directly
node tools/validate-store-assets.js --android
node tools/validate-store-assets.js --android --json
```

This validates:
- App icon (512x512 minimum)
- Feature graphic (1024x500)
- Screenshot dimensions and count (minimum 2)

## Testing Tracks Overview

Google Play provides multiple testing tracks before production release:

| Track | Testers | Review Time | Use Case |
|-------|---------|-------------|----------|
| Internal | Up to 100 | Instant | Quick smoke testing, core team |
| Closed | Limited list | 3-5 days | Beta testers, stakeholder review |
| Open | Anyone can join | 3-5 days | Public beta, wide feedback |
| Production | All users | 1-7 days | Full public release |

### Internal Testing (Recommended Start)

- **Maximum testers:** 100 (you choose them)
- **Availability:** Instant (no review)
- **Best for:** Quick iteration, smoke testing
- **Note:** Can start before completing all store listing requirements

### Closed Testing

- **Testers:** You create and manage tester lists
- **Availability:** After Google review (3-5 days)
- **Best for:** Controlled beta testing
- **Note:** Required for personal accounts before production (12+ testers, 14+ days)

### Open Testing

- **Testers:** Anyone can join via Play Store
- **Availability:** After Google review
- **Best for:** Wide feedback collection
- **Note:** Shows as "Early access" in Play Store

### Production

- **Users:** All Play Store users
- **Availability:** After Google review
- **Best for:** Public release
- **Note:** First review typically longer (7+ days)

## First-Time Submission Requirements

### For ALL New Apps

1. **Manual AAB Upload Required**
   - First build must be manually uploaded
   - Download AAB from EAS: `eas build --platform android --profile production`
   - Upload to Play Console → Release → Production → Create release
   - After first release, EAS `--auto-submit` works

2. **Complete Store Listing**
   - App name, descriptions
   - App icon (512x512)
   - Feature graphic (1024x500)
   - At least 2 screenshots

3. **Complete App Content**
   - Content rating questionnaire
   - Target audience declaration
   - Data safety form
   - Privacy policy URL
   - Sensitive permission declarations (location, contacts, local network, all files, accessibility, SMS/call log, photo/video, QUERY_ALL_PACKAGES)
   - App access instructions + working reviewer credentials

4. **Account-level requirements**
   - Trader / non-trader status declared (EEA/UK law; required for all accounts by Feb 1, 2027)
   - Apps registered for Android developer verification (Play auto-registers most; register the rest)
   - Payments profile: Japan PSA authorization if selling into/out of Japan

### For Personal Developer Accounts (Post-Nov 2023)

Google requires additional verification for new personal accounts:

1. **Testing Requirement**
   - Must run closed testing with **12+ opted-in testers**
   - Testers must be opted in for **14+ continuous days**
   - Complete this BEFORE applying for production access

2. **Device Verification**
   - Must verify access to a physical Android device
   - Done via Play Console mobile app

3. **Timeline Impact**
   - Plan for 14+ days of closed testing
   - Then 7+ days for production review
   - Total: ~3 weeks minimum for first release

**Organisation accounts are EXEMPT from the 14-day testing requirement.**

## Store Listing Requirements

### Text Content

| Field | Max Length | Required |
|-------|------------|----------|
| App name | 30 chars | Yes |
| Short description | 80 chars | Yes |
| Full description | 4000 chars | Yes |

**Content Rules:**
- No competitor names or trademarks
- No pricing information (use IAP sections)
- No excessive keywords (keyword stuffing)
- Must match actual app functionality

### Graphics

| Asset | Size | Format | Required |
|-------|------|--------|----------|
| App icon | 512x512 | PNG | Yes |
| Feature graphic | 1024x500 | PNG/JPG | Yes |
| Phone screenshots | Varies | PNG/JPG | Min 2 |
| Tablet screenshots | Varies | PNG/JPG | If tablet support |

**Screenshot Guidelines:**
- Show actual app functionality
- No device frames with non-Android devices
- No misleading content
- Minimum 2, maximum 8 per device type

## App Content Requirements

### Content Rating

Complete the IARC questionnaire:
- Answer honestly about content
- Categories: Violence, Sexual content, Language, etc.
- Automatic rating assignment based on answers
- **Unrated apps will be rejected**

### Target Audience

Declare your target age group:
- Under 13 (additional requirements apply)
- 13-17
- 18+
- All ages

**If targeting children:**
- Must comply with Families Policy
- Additional content restrictions
- Teacher Approved program (optional)

### Data Safety

Declare your app's data practices:
- What data is collected
- How data is used
- Is data shared with third parties
- Security practices (encryption, deletion)

**Must be accurate** - Google may verify against actual app behaviour.

### Privacy Policy

Required for ALL apps that:
- Collect personal data
- Handle sensitive permissions
- Target children

**Requirements:**
- Accessible URL (HTTPS)
- Also accessible from within the app
- Must describe data practices accurately

## In-App Products

### Product Types

| Type | Description | Use Case |
|------|-------------|----------|
| One-time | Single purchase, permanent | Premium features, remove ads |
| Subscription | Recurring payment | Premium access, content |
| Consumable | Can be purchased multiple times | Credits, virtual currency |

### Subscriptions with Eligibility-Based Discounts (Oct 2026 policy)

Student/teacher/senior-style plans with ongoing eligibility discounts must clearly disclose, on the offer itself:
- Eligibility criteria
- How eligibility is verified
- The price/plan the user moves to and benefit changes when eligibility ends

### AI / Agentic Purchases

Digital goods bought through an in-app AI agent still fall under the Payments policy (Play Billing or an approved alternative billing program). See the AI/agentic guidance linked in `references/play-policy-2026.md`.

### Subscription Configuration

**Base Plans:**
- Define pricing period (monthly, yearly, etc.)
- Set prices per country
- Configure grace period

**Offers:**
- Free trials
- Introductory prices
- Upgrade/downgrade offers

**Grace Period:**
- Days after failed payment before subscription ends
- Recommended: 7-30 days

### Product Status

| Status | Meaning |
|--------|---------|
| Active | Available for purchase |
| Inactive | Not available (draft or disabled) |
| Pending | Awaiting review |

## Release Management

### Creating a Release

1. Navigate to Release → [Track] → Create new release
2. Upload AAB file (or use Play App Signing)
3. Add release notes
4. Review and roll out

### Release Notes

Required for closed/open testing and production:
- Describe what's new in this version
- Keep concise and user-friendly
- Localise for target markets

### Staged Rollouts (Production)

For production releases, you can:
- Start with a percentage of users
- Monitor for issues
- Gradually increase or halt

**Recommended for major updates:**
- Start at 5-10%
- Monitor crash rates and reviews
- Increase over 3-7 days

## Common Rejection Reasons

### Policy Violations

1. **Deceptive Behaviour**
   - App doesn't match description
   - Hidden functionality
   - Misleading permissions
   - Manipulating the review process (detecting reviewers, dormant features, remote code adding features after review, broken reviewer credentials)

2. **Privacy Issues**
   - Missing/inaccessible privacy policy
   - Undeclared data collection
   - Data safety form inaccurate

3. **Content Issues**
   - Age rating mismatch
   - Inappropriate content for declared audience
   - Copyrighted/trademarked content

4. **Restricted Permissions (most common 2026–27 rejections)**

| Permission | Allowed only when | Use instead |
|-----------|-------------------|-------------|
| `ACCESS_FINE_LOCATION` | Coarse and location button can't work; declaration | `ACCESS_COARSE_LOCATION`, Android location button (API 37+, required for one-time precise use) |
| `ACCESS_BACKGROUND_LOCATION` | Core feature; declaration + review | Foreground-only location, Geofence API |
| `ACCESS_LOCAL_NETWORK` (API 37+) | Core feature and device pickers insufficient; declaration | System device pickers / `NsdManager` |
| `MANAGE_CONTACTS` | Core feature and intents insufficient; declaration | `ACTION_INSERT` / `ACTION_EDIT` intents |
| `READ_CONTACTS` (API 37+) | Contact Picker insufficient; declaration | Android Contact Picker |
| `MANAGE_EXTERNAL_STORAGE` | File managers, backup, antivirus etc.; access review | Storage Access Framework, MediaStore |
| `READ_MEDIA_IMAGES/VIDEO` | Photo Picker insufficient; declaration | Photo Picker |
| `READ_SMS`, `READ_CALL_LOG` | Default handler or listed exception; declaration | SMS Retriever, SMS User Consent, Digital Credentials APIs |
| AccessibilityService | `isAccessibilityTool=true` only for disability tools; else declaration + prominent disclosure | — |
| AppFunctions | Must not deceive/manipulate AI agents, bypass security, or interfere with apps | — |
| `QUERY_ALL_PACKAGES` | Approved use cases; declaration | `<queries>` element |

Always check the **merged** manifest — SDKs often add restricted permissions.

### Technical Issues

1. **API Level**
   - Since Aug 31, 2026: new apps and updates must target **API 36** (Android 16); Wear OS and Automotive API 35; TV and XR API 34
   - Existing apps must target API 35+ to stay visible to new users on newer Android versions
   - Extension (if requested) ends Nov 1, 2026

2. **64-bit Requirement**
   - Must include 64-bit native libraries
   - arm64-v8a required

3. **Signing Issues**
   - Must use same signing key for updates
   - Consider Play App Signing for key management

4. **16 KB Page Size**
   - Apps targeting API 35+ with native (NDK) libraries must support 16 KB pages; updates that don't are blocked from Feb 1, 2027
   - Rebuild/upgrade native libs and SDKs (NDK r28+, AGP 8.5.1+)

5. **Technical Quality (from Feb 2027)**
   - Memory P90 thresholds per device RAM tier (Android vitals → Memory)
   - ≥25% code optimization for apps with >10 MB DEX (games >50 MB) — enable R8 minify + resource shrinking
   - From Apr 2027: zero-tap sign-in restoration via Restore Credentials API for apps with sign-in

## Review Timelines

| Scenario | Typical Timeline |
|----------|------------------|
| Internal testing | Instant |
| Closed/Open testing (first) | 3-5 days |
| Closed/Open testing (updates) | 1-3 days |
| Production (first app) | 7+ days |
| Production (updates) | 1-3 days |
| Policy appeal | 7-14 days |

**Note:** Holiday periods may extend review times.

## Play Console Navigation

### Key Sections

- **Dashboard:** App overview and status
- **Grow → Store presence:** Store listing, settings
- **Policy and programs → App content:** Content rating, data safety, etc.
- **Monetize → Products:** In-app products, subscriptions
- **Release → Testing/Production:** Release management
- **Quality → Android vitals:** Crash rates, ANRs

### Direct URLs

```
Base: https://play.google.com/console/u/0/developers/{dev_id}/app/{app_id}

Store listing:     .../store-listing
Content rating:    .../content-rating
Data safety:       .../data-safety
In-app products:   .../managed-products
Subscriptions:     .../subscriptions
Internal testing:  .../tracks/internal-testing
Closed testing:    .../tracks/closed-testing
Open testing:      .../tracks/open-testing
Production:        .../production
```

## EAS Integration

### First Release Workflow

```bash
# 1. Build production AAB
eas build --platform android --profile production

# 2. Download from EAS dashboard
# 3. Manually upload to Play Console
# 4. Complete store listing and content
# 5. Submit for review
```

### Subsequent Releases

```bash
# Auto-submit to internal track
eas build --platform android --profile production --auto-submit

# Or specify track in eas.json
# submit.production.android.track: "internal"
```

### Service Account for Auto-Submit

1. Create Google Cloud service account
2. Grant Play Console API access
3. Assign "Release manager" permissions
4. Download JSON key
5. Reference in `eas.json`:

```json
{
  "submit": {
    "production": {
      "android": {
        "serviceAccountKeyPath": "./play-store-credentials.json",
        "track": "internal"
      }
    }
  }
}
```

## Best Practices

1. **Start with internal testing** - No review delay, instant distribution
2. **Complete store listing early** - Can take time to prepare assets
3. **Be accurate in data safety** - Google verifies claims
4. **Plan for 14-day testing** - If personal account, factor this in
5. **Use staged rollouts** - Catch issues before full release
6. **Monitor Android vitals** - Crash rates affect visibility
7. **Respond to reviews** - Especially negative ones
8. **Keep keys secure** - Use Play App Signing if possible
9. **Audit permissions every release** - Run the checklist in `references/play-policy-2026.md`
10. **Use Play Age Signals** (`com.google.android.play:age-signals`) where age-appropriate experiences are required (Brazil, Texas, more coming)
11. **Watch policy emails** - Each announcement gives ~30 days; update this skill when a new one lands
