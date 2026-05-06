# Privacy Policy — CompareMyKart

**Last updated:** 6 May 2026
**Effective date:** 6 May 2026

This Privacy Policy describes how **CompareMyKart** ("we", "our", "the App") collects, uses, stores, and shares your personal information when you use our Android mobile application and related backend services (collectively, the "Service"). The Service is operated by the publisher listed at the end of this document.

By installing or using CompareMyKart, you confirm that you have read and agreed to this Privacy Policy. If you do not agree, please do not install or use the App.

---

## 1. Who we are and how to contact us

**App publisher:** CompareMyKart
**Contact email:** yashisbest11@gmail.com
**Website:** https://www.comparemykart.com
**Country of operation:** India (Greater Noida, Uttar Pradesh)

For any privacy concerns, data access requests, deletion requests, or grievances, write to the email above. We respond within 30 days as required under the Digital Personal Data Protection Act, 2023.

---

## 2. What CompareMyKart does

CompareMyKart is a **price-comparison utility for food-delivery platforms in India**. When you have an open cart on a supported food-delivery app (such as Zomato), and you tap the floating CompareMyKart button on top of that cart screen, the App reads the items currently displayed and matches the same items on other delivery platforms (Swiggy, Magicpin, EatClub, etc.) to show you which platform offers the lowest total price.

The App **does not place orders**. The user always completes their purchase on the original delivery platform. CompareMyKart only displays comparative price information.

---

## 3. Information we collect

We collect **only what is necessary** to deliver price comparisons. Specifically:

### 3.1 Information you provide directly
- **Phone number** — when you sign in to CompareMyKart using OTP (one-time password). Used to identify your account.
- **Delivery address & coordinates** — when you save a delivery address using the in-app map picker. Stored as latitude, longitude, locality, pincode, and a free-text label (e.g. "Home", "Office"). Required so we can request restaurant lists relevant to your delivery location on each delivery platform.
- **Login credentials of supported delivery platforms** — when you choose to compare prices, the App requests an OTP from the relevant delivery platform (e.g. Swiggy, Magicpin, EatClub). You enter that OTP into CompareMyKart, which forwards it to the delivery platform on your behalf to obtain a session token. **CompareMyKart never sees or stores your delivery-platform password.** We only store the resulting session token, encrypted, on our servers, until you log out.

### 3.2 Information collected via the App's Accessibility Service
With your **explicit, in-app consent**, the App's Android Accessibility Service reads the **currently visible cart screen** of supported food-delivery apps when you tap the CompareMyKart floating button. From that screen we extract:
- Restaurant name
- Item names, quantities, prices
- Subtotal, taxes, delivery charges, applied coupons

The Accessibility Service does **not** monitor any other app, does **not** run in the background, and does **not** capture screens you have not explicitly chosen to compare. See the section "Use of Accessibility Service" below for full details.

### 3.3 Information collected automatically
- **Device information** — Android version, device model, app version, time zone — used to send the right-formatted requests to delivery platforms and to debug crashes.
- **Approximate location (when permitted)** — only when you grant the Location permission. Used as a fallback for the map address picker.
- **Usage analytics & crash logs** — anonymised information about which screens you visited, which actions failed, and stack traces of crashes. Used only to improve reliability.

### 3.4 What we do NOT collect
- We do **not** collect, view, or store your bank account, debit card, credit card, UPI handle, or any payment instrument.
- We do **not** collect your social-media accounts, contacts, photos, SMS messages, or call logs.
- We do **not** scrape any app screen other than the cart screen of supported delivery apps, and only when you explicitly trigger it.

---

## 4. How we use your information

We use the data described above only for these purposes:

1. **To compare prices** — match the items in your cart against the menus of other delivery platforms.
2. **To log you in to your existing accounts on delivery platforms**, with your consent and your OTP, so we can retrieve menu prices and apply available coupons relevant to **your** account.
3. **To save your delivery preferences** so you don't re-enter your address every time.
4. **To improve the App** — diagnose bugs, identify which delivery platforms are unreliable, measure success rate of price matches.
5. **To comply with law** — respond to lawful requests from Indian authorities under applicable statutes.

We do **not** use your data for advertising-network targeting, profiling for credit scoring, sale to third parties, or any purpose unrelated to the Service.

---

## 5. How we store and secure your information

- Data is stored on **MongoDB Atlas** (cloud database, hosted in an Indian region) and on virtual servers located in India.
- All data in transit between the App and our servers is encrypted with **HTTPS/TLS 1.2+**.
- Delivery-platform session tokens are encrypted at rest using application-level encryption before being stored.
- Access to the production database is restricted to our authorised engineering personnel and is logged.

No system is perfectly secure. While we follow industry-standard practices, you acknowledge that you provide your data at your own risk.

---

## 6. Sharing of information

CompareMyKart **does not sell your personal data** to anyone, ever.

We share data only in these limited circumstances:

- **With delivery platforms (Zomato, Swiggy, Magicpin, EatClub, etc.)** — exclusively for the purpose of fetching menus, prices, and coupons relevant to your account, on your direct instruction. We send your phone number, OTP, address, and cart contents as required by their public APIs. These platforms have their own privacy policies; please review them separately.
- **With our infrastructure providers** — MongoDB Atlas, Utho (Indian VPS), Cloudflare (CDN/DNS) — strictly for hosting the Service. They are bound by data-processing terms requiring confidentiality.
- **With law enforcement or regulators** — only when we receive a valid legal order under Indian law.

---

## 7. Use of Accessibility Service (important — required Play Store disclosure)

Android Accessibility Services are powerful and can read screen content of any app. Google requires apps that use Accessibility Service to disclose precisely how it is used. Here is our disclosure:

### Why CompareMyKart uses Accessibility Service
The cart screens of major Indian delivery apps (Zomato in particular) do not expose a public API for reading the user's current cart. The only reliable way to know which items are in your cart, with their prices, variants, and addons, is to read what the screen is displaying. Accessibility Service is the only Android API that allows this.

### Strict limits we put on ourselves
- The service reads **only when you tap the CompareMyKart floating bubble** on top of a supported delivery app's cart screen.
- It reads **only the cart screen** of supported delivery apps. Other screens of those apps, and all screens of all other apps, are ignored.
- It runs **only while the app is in use** — there is no background passive monitoring, no keystroke logging, no screenshot capture.
- It captures **structured cart data only** (item names, quantities, prices) — not photos, not personal messages, not chats.
- The captured cart data is sent to our backend over HTTPS, used to query other delivery platforms for matching prices, and then discarded after the comparison is shown to you.
- You can revoke this permission at any time from **Android Settings → Accessibility → CompareMyKart**, and the App will continue to function for non-accessibility features (e.g. saved addresses).

### Consent
Before the Accessibility Service is enabled, the App shows a clear consent screen explaining the above. The service cannot be enabled silently or by default — Android requires the user to navigate to Settings and explicitly toggle it on.

---

## 8. Permissions the App requests

| Permission | Purpose | Required? |
|---|---|---|
| Internet | Communicate with our backend and delivery platform APIs | Yes |
| Location (Approximate / Precise) | Pre-fill the address picker with your current location | Optional — App works without it if you enter address manually |
| Foreground Service | Show the floating "Compare" bubble overlay during your delivery-app session | Required for compare feature |
| System Alert Window (display over other apps) | Show the floating "Compare" bubble | Required for compare feature |
| Accessibility Service | Read the cart screen when you tap the bubble | Required for compare feature; revocable any time |
| Receive SMS (if applicable) | Auto-fill OTPs sent to your phone for faster login | Optional |

You may deny any of these permissions; the App degrades gracefully where possible.

---

## 9. Data retention

- **Your account profile** (phone number, addresses) — kept until you delete your account. To delete, email us at yashisbest11@gmail.com.
- **Login sessions for delivery platforms** — kept until they expire (set by the respective platform, typically 30–90 days) or until you log out from CompareMyKart.
- **Cart-comparison history** — kept for 30 days for debugging and support, then automatically purged.
- **Crash logs and analytics** — kept for 180 days, anonymised.

You may request earlier deletion at any time.

---

## 10. Your rights under Indian law (DPDP Act 2023)

Under the Digital Personal Data Protection Act, 2023, you have the right to:
- **Access** the personal data we hold about you.
- **Correction** of inaccurate or outdated data.
- **Erasure** of your data, subject to lawful retention exceptions.
- **Withdraw consent** for any processing that was based on your consent.
- **Grievance redressal** — if your concerns are not addressed satisfactorily, you may approach the Data Protection Board of India.

To exercise any of these, write to **yashisbest11@gmail.com** with subject line "Privacy Request".

---

## 11. Children's privacy

CompareMyKart is intended for users **18 years of age or older**. We do not knowingly collect data from children under 18. If you believe we have inadvertently collected such data, contact us immediately so we can delete it.

---

## 12. International transfers

Our infrastructure is hosted in India. However, MongoDB Atlas may replicate data across other geographies as part of its standard cloud-resilience operations, all under contractual data-protection guarantees. By using the Service, you consent to such transfers.

---

## 13. Changes to this Privacy Policy

We may update this Privacy Policy from time to time. The "Last updated" date at the top reflects the most recent revision. Material changes will be notified to you within the App at least 7 days before they take effect. Continued use after the effective date constitutes acceptance.

---

## 14. Trademarks and third parties

"Zomato", "Swiggy", "Magicpin", "EatClub" and other delivery-platform names referenced in CompareMyKart are trademarks of their respective owners. CompareMyKart is **not affiliated with, endorsed by, or sponsored by** any of these platforms. Use of those names is solely to identify the platforms with which CompareMyKart is interoperable.

---

## 15. Grievance Officer

In compliance with the Information Technology Act, 2000, and rules made thereunder:

**Grievance Officer:** Yash Gupta
**Email:** yashisbest11@gmail.com
**Address:** C4 902, Eco Village 2, Greater Noida West, Uttar Pradesh 201318, India
**Response time:** within 15 working days of receipt of complaint.
