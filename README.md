# CompareMyKart — Legal Documents

This repo hosts the **public legal documents** for CompareMyKart, the price-comparison Android app for Indian food-delivery platforms.

| Document | URL once hosted on GitHub Pages |
|---|---|
| [Privacy Policy](privacy.md) | https://yashisbest.github.io/comparemykart-legal/privacy |
| [Terms of Service](terms.md) | https://yashisbest.github.io/comparemykart-legal/terms |
| [Accessibility Service Disclosure](accessibility-disclosure.md) | https://yashisbest.github.io/comparemykart-legal/accessibility-disclosure |

---

## How to host these on GitHub Pages (10 minutes)

### Step 1 — Create the repo
1. Go to https://github.com/new
2. Repo name: `comparemykart-legal`
3. Visibility: **Public** (Pages requires it for free tier)
4. Tick "Add a README file" → click **Create repository**

### Step 2 — Upload these files
Either:
- **Web upload:** click **Add file → Upload files**, drag the 4 markdown files (`privacy.md`, `terms.md`, `accessibility-disclosure.md`, `README.md`), commit
- **CLI:**
  ```
  git clone https://github.com/yashisbest/comparemykart-legal
  cd comparemykart-legal
  cp <local path>/legal/*.md .
  git add . && git commit -m "Add legal docs" && git push
  ```

### Step 3 — Enable GitHub Pages
1. Repo → **Settings → Pages**
2. Source: **Deploy from a branch**
3. Branch: **main**, folder: **/ (root)**
4. **Save**
5. Wait ~1 minute. URL will be: `https://yashisbest.github.io/comparemykart-legal/`

### Step 4 — Verify
Open in browser:
- `https://yashisbest.github.io/comparemykart-legal/privacy` → should render the privacy policy as styled HTML
- `https://yashisbest.github.io/comparemykart-legal/terms`
- `https://yashisbest.github.io/comparemykart-legal/accessibility-disclosure`

GitHub Pages auto-renders `.md` to HTML using the default Jekyll theme. Good enough for Play Store review.

### Step 5 — Use these URLs in Play Console

In the Play Console listing for CompareMyKart:
- **Privacy policy** field → paste `https://yashisbest.github.io/comparemykart-legal/privacy`
- **Data Safety** form → reference the same URL when asked about data handling

In the App's in-app consent screens:
- "Read our Privacy Policy" links to `/privacy`
- "Read about Accessibility Service" links to `/accessibility-disclosure`

---

## Update strategy

Whenever you change the App (new permission, new platform supported, new feature):
1. Update the relevant `.md` file in this repo
2. Update the **"Last updated"** date at the top
3. Commit + push — GitHub Pages auto-rebuilds in 1 minute
4. If the change is material (new data collection, etc.), notify users in-app per the policy.

---

## What still needs work before Play Store submission

- [ ] **Custom domain** (optional): add `legal.comparemykart.com` CNAME → `yashisbest.github.io`. Looks more professional but GitHub Pages URL works fine for Play Store review.
- [ ] **In-app links** in `compare-app-main` source — point Privacy / Terms buttons to these URLs.
- [ ] **Data Safety form on Play Console** — fill out using the data-collection list in `privacy.md` Section 3.
- [ ] **Accessibility declaration video** — Play Console asks for a screen recording showing the consent flow. Use `accessibility-disclosure.md` Section 7's data flow as the script.
- [ ] **Replace `yashisbest` in the GitHub URLs** with your actual GitHub username if different.
