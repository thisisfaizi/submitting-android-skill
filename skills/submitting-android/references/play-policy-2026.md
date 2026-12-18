# Google Play Policy Compliance Reference (updated Oct 30, 2026)

Source: Google Play policy announcement of **October 29, 2026**, plus the linked Help Center pages as read on Oct 30, 2026. Developers get **at least 30 days from Oct 29, 2026** to comply with the new/updated policies; several items carry later enforcement dates (below). Always re-check the [Policy Deadlines table](https://support.google.com/googleplay/android-developer/table/12921780) before a release — dates move.

## 1. Deadline calendar

| Date | Requirement | Applies to |
|------|-------------|-----------|
| Aug 31, 2026 (passed) | New apps + updates must target **API 36** (Wear OS / Automotive: API 35; TV / XR: API 34). Existing apps must target API 35 to stay visible to new users on newer devices | All Play apps |
| **Nov 1, 2026** | End of the target-API extension window (only if an extension was granted) | Apps that requested an extension |
| Nov 2026 | **Trader status** must be declared in Play Console (new Console requirement); hard deadline **Feb 1, 2027** | Every developer account |
| Nov 28, 2026 (approx.) | 30-day compliance window from the Oct 29 announcement ends | New/updated policies below |
| **Dec 1, 2026** | **Japan payments authorization** (PSA payment-collection authorization in Payments Center) or payouts are **held globally** | Anyone selling into Japan from abroad, or out of Japan to other countries |
| **Jan 27, 2027** | Location policy mandatory (minimum scope, location button, fine-location declaration); READ_CONTACTS limited to when the Contact Picker is insufficient (API 37+); **phone-call account verification removed** as a READ_CALL_LOG use case; Geofencing removed as a foreground-service use case (use the Geofence API); subscription eligibility-discount disclosures | Apps using those permissions/features |
| **Feb 1, 2027** | Trader declaration deadline; **16 KB page size** — updates of apps targeting API 35+ that don't support 16 KB pages can't be released | All accounts / apps with native (NDK) code |
| **Feb 2027** | App quality: **memory thresholds** + **code optimization ≥25%** (shrinking/obfuscation/optimization) | Apps with >10 MB DEX, games >50 MB DEX; memory on 4–16 GB phones/tablets |
| Mar 1, 2027 | Trader contact details, D-U-N-S and ToS link shown publicly on store listing | Trader accounts |
| Apr 2027 | **Zero-tap sign-in restoration** (Restore Credentials API) for apps with sign-in | Apps with user accounts (games currently out of scope) |
| Apr 14, 2027 | **AppFunctions** policy enforcement | Apps exposing AppFunctions |
| Aug 25, 2027 | **Local Network** and **Manage Contacts** permission declarations enforced | Apps requesting ACCESS_LOCAL_NETWORK / MANAGE_CONTACTS |

> The Oct 29 email lists Local Network, Manage Contacts and AppFunctions as "new policies" with a 30-day window, while the preview policy page shows later enforcement dates (Apr/Aug 2027). Plan to the earlier date: stop requesting these permissions now unless you will file the declaration.

## 2. New policies (Oct 29, 2026)

### Local Network permission — `ACCESS_LOCAL_NETWORK`
- Apps **targeting Android 17 (API 37+)** may request it **only if needed for core functionality and device pickers are insufficient** (e.g. `NsdManager`-based discovery / system device pickers).
- Must submit a **Play Console declaration** explaining why device pickers aren't enough.
- Typical legit cases: smart-home controllers, casting/media servers, LAN file transfer, printer/IoT management. Analytics or "scan the network" features do not qualify.
- Action: audit for mDNS/SSDP/raw-socket LAN scanning; prefer system pickers / companion device pairing.

### Manage Contacts permission — `MANAGE_CONTACTS`
- Restricted to apps whose **core functionality** needs it **and** where system intents are insufficient. Requires a **Play Console declaration** (contact editing / writing / management, and why intents won't do).
- Everyone else must use narrowly scoped platform intents: `Intent.ACTION_INSERT` (add contact) and `Intent.ACTION_EDIT` (edit contact) with `ContactsContract`.
- Related (Jan 27, 2027): apps targeting API 37+ may request `READ_CONTACTS` only if the **Android Contact Picker** is insufficient — declaration required. Never publish non-public contact data without the data subject's authorization.

```kotlin
// Add a contact without MANAGE_CONTACTS / WRITE_CONTACTS
val intent = Intent(ContactsContract.Intents.Insert.ACTION).apply {
    type = ContactsContract.RawContacts.CONTENT_TYPE
    putExtra(ContactsContract.Intents.Insert.NAME, name)
    putExtra(ContactsContract.Intents.Insert.PHONE, phone)
}
startActivity(intent)
```

### AppFunctions API
- AppFunctions (exposing app capabilities to on-device AI agents) must follow **all** existing Play policies.
- **Strictly prohibited:** deceiving or manipulating AI agents, bypassing security controls, interfering with other apps.
- Function metadata/descriptions must accurately match runtime behaviour (no mismatch); scope each function to what it needs. No hidden prompts/instructions aimed at agents in returned data.
- Sensitive actions (payments, sending messages, deleting data) should still require user confirmation in-app.

## 3. Updated policy

### Subscriptions with ongoing eligibility-based discounts (e.g. student, teacher, senior plans) — effective Jan 27, 2027
Offer terms must clearly disclose, without the user having to take extra action to see them:
1. **Eligibility criteria** (clear and valid).
2. **How eligibility is verified** (the verification process, how often re-verified).
3. **Post-eligibility changes** — the non-discounted price or the plan the user moves to when eligibility ends, and any change in benefits.

Put this on the paywall/offer screen and in the store listing, not only in ToS.

## 4. Clarifications (enforcement unchanged, but check your app)

### Location (mandatory Jan 27, 2027)
- Use the **minimum location scope** for core functionality.
- Apps **targeting Android 17 (API 37+)**: if precise location is only needed for **one-time / infrequent, user-initiated** actions, you **must use the Android location button** (declare the `onlyForLocationButton` flag in the manifest per the Android 17 docs).
- `ACCESS_FINE_LOCATION` only if neither the location button nor `ACCESS_COARSE_LOCATION` can support the feature → **Play Console declaration** required (foreground and background location declarations).
- Foreground-service location only when continuing a direct user-initiated action, stopped right after. Geofencing is no longer a valid foreground-service use case — use the Geofence API.

### All Files Access — `MANAGE_EXTERNAL_STORAGE`
- Minimum scope: only when Storage Access Framework / MediaStore / platform intents are insufficient (file managers, backup/restore, antivirus, document management with on-device file search).
- Not allowed for media access or user-picked file selection. Requires access review + declaration; prompt users to enable it under **Special app access**.
- Also: `READ_MEDIA_IMAGES` / `READ_MEDIA_VIDEO` (API 33+) only if the **Photo Picker** is insufficient — declaration required. `QUERY_ALL_PACKAGES` is restricted and needs a declaration.

### Accessibility API — `isAccessibilityTool`
- Set `android:isAccessibilityTool="true"` **only** if the app's core purpose is directly supporting people with disabilities. Those apps are exempt from prominent-disclosure/consent rules.
- All other AccessibilityService apps: **Play Console accessibility declaration** + in-app **prominent disclosure with affirmative consent**, and document the use in the store listing.
- Never use it to change settings without permission, block uninstall/disable, bypass security/privacy controls or notifications, deceptively change UI, record call audio remotely, or run an **autonomous agent** that plans and executes actions.

### Deceptive Behavior — manipulating review
- App must behave identically for reviewers and users. Prohibited: detecting the review environment to hide features, dormant/hidden features, remotely downloading code that adds functionality not present at review, obfuscating code to hide violations, fake demo credentials that don't work.
- Always provide working **App access** instructions/test credentials in Play Console.

### SMS / Call Log permission groups
- New exception: **Government or authorized mobile network operator** apps may use `READ_CALL_LOG` for **Quality of Service reporting**.
- Backup-and-restore exception: app must demonstrate it can **restore data back to the device's default SMS/Phone handler**.
- **Jan 27, 2027:** account verification via **phone call** is no longer a permitted `READ_CALL_LOG` use case. Use alternatives:
  - **SMS Retriever API** (no permission; you control the SMS format with app hash)
  - **SMS User Consent API** (no SMS permission; user consents to share a single message; use when you can't control the format)
  - **Digital Credentials API** for phone-number verification
- Still: apps must be the default SMS/Phone/Assistant handler before requesting these permissions, unless an approved exception applies; declare via the Permissions Declaration Form.

### Families Self-Certified Ads SDK Program
- New ad SDK applicants can now join. Apps whose audience includes children must serve ads to children **only via self-certified ads SDK versions** (check the [participating SDK list](https://support.google.com/googleplay/android-developer/answer/12955712) and [SDK Index](https://play.google.com/sdks)); use neutral age screening for mixed audiences. Pin SDK versions to self-certified ones.

### Cryptocurrency
- Hong Kong: licensing now includes the **Virtual Asset Trading Platform (VATP) license**. New "Additional Options" section for apps qualifying for local regulatory exemptions.

### Payments — AI / agentic purchases
- Google published additional guidance on how the Payments policy applies to apps that facilitate **digital purchases through AI or agentic experiences**. Rule of thumb: if an AI agent in your app buys **digital** goods/services consumed in the app, Google Play Billing (or an approved alternative billing program) still applies; physical goods/services remain exempt. Read the [guidance](https://support.google.com/googleplay/android-developer/answer/10281818#AI_agentic_experience) before shipping agentic checkout.

## 5. Reminders and other requirements

- **Play Age Signals API** (beta, `com.google.android.play:age-signals`): returns age range (0–12, 13–15, 16–17, 18+ or custom ranges) and verification status at runtime; Android 6.0+. Live for users in Brazil (Digital ECA) and Texas (SB2420), more regions/global coming. Use it to tailor features, content and safety settings; use signals only for age-appropriate experiences and per its terms.
- **Trader status**: Play Console → *Manage account → Account details → About you*; per app under *Policy and programs → App content*. Traders must provide ToS link, contact phone (personal accounts: address shown publicly). Non-compliance → update blocks/removal.
- **Japan**: complete the PSA authorization from the email/Play Console/Payments Center invitation by **Dec 1, 2026**, and the ISA disclosures if selling into Japan.
- **Android developer verification**: Play auto-registers ~99% of apps; manually register remaining apps (and any sideloaded/outside-Play apps) in Play Console. Protections started Sep 30, 2026 in Brazil, Indonesia, Singapore, Thailand; global in 2027.
- **App quality (Feb 2027)**: P90 memory thresholds by device RAM (e.g. 4 GB device: 2 GB foreground / 1 GB background for apps); bitmap memory >200 MB background flagged; **≥25% code optimization** for apps with >10 MB DEX (games >50 MB) — enable R8 (`isMinifyEnabled = true`, `isShrinkResources = true`). Check *Android vitals → Memory*.
- **16 KB page size**: rebuild all NDK `.so` libraries (and update SDKs that ship them) with 16 KB ELF alignment; AGP 8.5.1+ / NDK r28+ align by default. Check with the APK Analyzer or `zipalign -c -P 16 -v 4 app.apk`.
- **Cars**: games category is GA for car form factors — can publish to open testing and production.
- **Android XR**: updated quality guidelines for immersive/augmented experiences and XR glasses.

## 6. Pre-submission policy checklist

- [ ] `targetSdk` = 36 (phone/tablet); native libs 16 KB aligned; R8 enabled
- [ ] Merged manifest audited (`./gradlew :app:processReleaseManifest`, or Play Console *App bundle explorer*) — no restricted permission pulled in by an SDK without a declaration
- [ ] Location: coarse by default; location button for one-time precise; fine-location declaration filed if still needed
- [ ] Contacts: Contact Picker / `ACTION_INSERT` / `ACTION_EDIT` instead of `READ_CONTACTS` / `MANAGE_CONTACTS`
- [ ] Local network: system device pickers instead of `ACCESS_LOCAL_NETWORK`
- [ ] Media: Photo Picker instead of `READ_MEDIA_*`; SAF/MediaStore instead of `MANAGE_EXTERNAL_STORAGE`
- [ ] OTP/verification: SMS Retriever / SMS User Consent / Digital Credentials — no `READ_SMS` / `READ_CALL_LOG`
- [ ] Accessibility: `isAccessibilityTool` only for disability tools; otherwise declaration + prominent disclosure
- [ ] AppFunctions: descriptions match behaviour; no agent manipulation
- [ ] Subscriptions: eligibility discounts disclose criteria, verification and post-eligibility price
- [ ] Ads in child-directed apps: only self-certified Families ads SDK versions
- [ ] App access credentials for reviewers work; app behaves identically under review
- [ ] Account-level: trader status declared, Japan authorization done, apps registered for developer verification
- [ ] Data safety form and privacy policy updated for any change above

## Links
- [Policy announcement & deadlines](https://support.google.com/googleplay/android-developer/table/12921780)
- [Permissions & APIs (preview, upcoming)](https://support.google.com/googleplay/android-developer/answer/16909972)
- [Permissions & APIs (current)](https://support.google.com/googleplay/android-developer/answer/16558241)
- [Subscriptions preview](https://support.google.com/googleplay/android-developer/answer/18204939)
- [SMS / Call Log](https://support.google.com/googleplay/android-developer/answer/10208820)
- [Deceptive Behavior](https://support.google.com/googleplay/android-developer/answer/17006354)
- [Payments](https://support.google.com/googleplay/android-developer/answer/9858738)
- [Trader status](https://support.google.com/googleplay/android-developer/answer/17594752)
- [Technical quality requirements](https://support.google.com/googleplay/android-developer/answer/17492799)
- [Target API](https://support.google.com/googleplay/android-developer/answer/11926878)
- [Play Age Signals](https://developer.android.com/google/play/age-signals/use-age-signals-api)
- [PolicyBytes video](https://goo.gle/policybytes426)
