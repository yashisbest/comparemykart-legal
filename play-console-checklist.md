# Play Console Submission Checklist — CompareMyKart

Pre-filled answers for the Play Console forms. Use as a copy-paste reference. Fields marked **REQUIRED** block the submit button.

---

## A. Privacy & Data Safety form

This is the most rigorous form. Honest answers below, derived from the Privacy Policy.

### A.1 Data collection and security

**Does your app collect or share any of the required user data types?** → **Yes**

**Is all of the user data collected by your app encrypted in transit?** → **Yes** (HTTPS/TLS for all network calls — verified)

**Do you provide a way for users to request that their data is deleted?** → **Yes** (email request, Section 9 of Privacy Policy)

### A.2 Data types collected

For each row below, mark "Collected", "Shared", and Purpose.

| Data type | Collected | Shared | Purposes |
|---|---|---|---|
| **Name** | No | — | — |
| **Email address** | No | — | — |
| **User ID** | Yes | No | App functionality, Account management |
| **Phone number** | Yes | **Yes** (with delivery platforms, on user instruction, for OTP login) | Account management, App functionality |
| **Address** | Yes | **Yes** (with delivery platforms, for restaurant lookup) | App functionality |
| **Photos** | No | — | — |
| **Audio files** | No | — | — |
| **Files and docs** | No | — | — |
| **Calendar events** | No | — | — |
| **Contacts** | No | — | — |
| **App activity (in-app search, viewed pages)** | Yes | No | Analytics, App functionality |
| **In-app actions (taps, gestures)** | No | — | — |
| **Web browsing history** | No | — | — |
| **Diagnostics (crash logs, perf)** | Yes | No | Analytics |
| **Device or other IDs** | Yes | No | Analytics, App functionality |
| **Approximate location** | Yes (only with permission) | **Yes** (with delivery platforms) | App functionality |
| **Precise location** | Yes (only when user picks address) | **Yes** | App functionality |
| **Payment info** | **No** | — | — |
| **Purchase history** | No | — | — |
| **Credit score** | No | — | — |
| **Other financial info** | No | — | — |
| **Health and fitness data** | No | — | — |
| **Messages (SMS/email content)** | No | — | — |
| **Photos / videos** | No | — | — |

### A.3 Optional/Required data classifications

For each "Yes" above, also indicate:
- **User ID** — Required (cannot opt out, needed for account)
- **Phone number** — Required (login)
- **Address** — Required (for compare feature; user can choose not to use compare)
- **App activity** — Required (basic analytics)
- **Diagnostics** — Required
- **Device IDs** — Required
- **Approximate / precise location** — **Optional** (user can decline; app still works)

---

## B. App access (test login for Google reviewers)

Google reviewers need to actually use the app to validate accessibility-service claims. They need a test account.

**Provide test credentials** field:
- Phone number used for OTP: `+91 [provide a separate test phone you control — DO NOT use your personal one]`
- Instructions:
  ```
  1. Open the app, enter test phone number
  2. We will share the OTP at: support@comparemykart.com
     (or use the test SIM in the device)
  3. After login, the app shows 4 brand cards.
  4. Tap "Fetch Card" on Zomato — the app guides you to open Zomato cart and tap the floating bubble.
  5. Sample test cart: any restaurant with a small order works.
  6. Once Zomato cart is captured, tap Magicpin/Swiggy/EatClub to see comparisons.
  ```

If you don't want to provide test credentials, mark **"All app functionality is available without restrictions"** — but then the reviewer may have trouble validating the accessibility flow, increasing rejection risk.

---

## C. Content rating questionnaire

Use category **Utility / Productivity**. Sample answers:

- **Violence** → No
- **Sexuality** → No
- **Profanity** → No
- **Gambling / Lotteries** → No
- **Drugs / Tobacco / Alcohol** → No
- **User-generated content** → No
- **In-app purchases** → No (Day 1; change later if you add)
- **Shares user location** → Yes (with delivery platforms, on user instruction)
- **Personal information collection** → Yes (phone, address, cart contents)

Expected rating: **Everyone / IARC 3+**

---

## D. Target audience and content

- **Target age groups:** 18 and above (matches our Privacy Policy + Terms eligibility)
- **Are children one of your audiences?** → No
- **Does your app appeal to children?** → No
- **Apps designed for kids/families program** → **No** (do not enrol)

---

## E. Government and financial declarations

(From earlier signup form — same answers reused for app-level declarations.)

- Government app? → **No**
- Election app? → **No**
- News app? → **No**
- COVID app? → **No**
- Telehealth/medical app? → **No**
- Banking app? → **No**
- Personal loan app? → **No**
- Crypto app? → **No**
- Tobacco app? → **No**
- Real-money gambling app? → **No**
- Other financial product/service? → **No** (price comparison ≠ financial product)

---

## F. Ads

- **Does your app contain ads?** → **No** (Day 1 launch). Update to "Yes" when you actually integrate ads (AdMob etc.)

---

## G. Permissions declaration

For sensitive permissions, Play Console asks for justification. Pre-written answers:

### Location (`ACCESS_FINE_LOCATION`)
> "CompareMyKart uses the user's precise location only when the user explicitly opens the address picker to set or update their delivery address. The app needs the location to compute restaurant distance and serviceability for cart comparisons. Users can deny this permission and manually enter their address; the app continues to function in that mode."

### Accessibility Service (`BIND_ACCESSIBILITY_SERVICE`)
> "CompareMyKart uses an Accessibility Service strictly to read the cart screen of supported food-delivery apps (Zomato, Swiggy, Magicpin, EatClub) at the moment the user taps a floating button. This is the only Android-supported way to introspect another app's current cart since these platforms do not expose a third-party cart API. The service is package-filtered to those apps only, runs only on user tap (not in background), captures only structured cart data (item names, prices, quantities) — no keystrokes, screenshots, or messages. Users can disable it any time from Android Settings → Accessibility. Full disclosure: https://yashisbest.github.io/comparemykart-legal/accessibility-disclosure"

### System Alert Window (`SYSTEM_ALERT_WINDOW`)
> "Used solely to display a small floating circular button on top of supported food-delivery apps. The button is the user's entry point to trigger a price comparison. It is shown only while a supported delivery app is in foreground."

### Foreground Service (`FOREGROUND_SERVICE`)
> "Used to keep the floating-button overlay alive while the user is actively browsing a supported food-delivery app, so the comparison flow can be triggered with a single tap."

### Receive SMS (`RECEIVE_SMS`)
**Recommendation: don't request this permission unless absolutely needed.** It triggers maximum scrutiny on Play Console. If you must (for OTP autofill from supported delivery platforms), use the **SMS Retriever API** instead, which doesn't require this permission. The codebase doesn't currently auto-read SMS — keep it that way.

---

## H. Store listing — assets you must prepare before submit

| Asset | Spec | Purpose |
|---|---|---|
| **App icon** | 512 × 512 PNG, 32-bit, transparent edges OK | Play Store + device home screen |
| **Feature graphic** | 1024 × 500 PNG/JPG, no alpha | Top banner of store listing |
| **Phone screenshots** | min 2, max 8, 16:9 or 9:16, 320–3840 px | Carousel on listing |
| **Short description** | 80 chars max | One-liner under app title |
| **Long description** | 4000 chars max | Full listing copy |
| **Promo video (optional)** | YouTube link, 30s recommended | Plays before screenshots |

Sample copy: see `app-description.md` in this repo.

---

## I. Submit for review

Final pre-submit checks:
- [ ] Privacy policy URL filled in store listing
- [ ] Data Safety form complete and matches Privacy Policy
- [ ] Content rating obtained (questionnaire passed)
- [ ] Target audience set to 18+
- [ ] All 12 declarations done
- [ ] Permissions justified
- [ ] Test credentials provided in App Access (or "no restrictions" + accept higher rejection risk)
- [ ] Signed AAB uploaded to **Production** track
- [ ] Internal Testing track ran ≥ 7 days with ≥ 5 testers
- [ ] At least 4 phone screenshots showing actual working flow

When all green: click **Submit for review**.

**Expected review timeline for accessibility-service apps: 14–28 days.**

If rejected for accessibility:
1. Read Google's specific objection (they always cite a policy section)
2. Tighten the in-app consent UI per their feedback
3. Update the Accessibility Disclosure page if needed
4. Appeal with an updated demo video
5. 60–80% of accessibility-app appeals succeed by 2nd attempt
