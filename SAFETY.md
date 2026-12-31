---
name: shahida-github-pages-safety-pro
description: Protect Shahida's GitHub account, public repositories and GitHub Pages sites (portfolio, games, client demos) from hacking, virus/malware, leaked secrets, errors and bugs. Use before publishing or updating anything on GitHub or GitHub Pages, when checking a live Pages site, when a strange issue/PR/email arrives, and for the monthly safety check. Free and phone-friendly; complements shahida_digital_safety_and_skill_vetting, which vets downloads before adoption.
---

# Shahida GitHub Pages Safety Pro

Designed by **Shahida Kaleem** · Coordinated by **Hadia Kaleem**

Original skill written for Shahida Studio, 2026-12-31. Her GitHub Pages
sites are portfolio pieces: a browser game, demos and pages clients may
open. The goal is simple — nobody can change her site, steal her account,
or use her page to harm a visitor, and a mistake never breaks the live
page for long.

Three layers, in order: **account** (who can log in), **repository**
(what is published), **page** (what the visitor's browser runs). A static
Pages site has no server to hack, so almost every real risk sits in the
account or in files she uploads herself.

## 1. Account safety — the master key

- One strong, unique password for GitHub, used nowhere else. A long
  phrase she can type on a phone beats a short clever one.
- **Two-factor authentication (2FA) on.** Phone path: GitHub app or
  github.com → profile picture → Settings → Password and authentication
  → Two-factor authentication → Enable. Prefer an authenticator app or
  passkey over SMS where offered.
- Save the **recovery codes offline** (paper in a safe place, or a photo
  in a locked folder). Never in the repository, never in chat, never in
  a screenshot sent to anyone. Each code works once; new codes cancel
  the old set.
- Never share a one-time code with anyone, including anyone claiming to
  be GitHub support, a teacher, or a client. GitHub staff never ask.
- **Phishing check before typing a password:** the address must be
  exactly `github.com`. Watch look-alikes (extra letters, `github-login`,
  `github.com.something-else`). Open GitHub from the app or a saved
  bookmark, not from a link in an email, issue, or message.
- Monthly, review **Settings → Sessions** (sign out devices she does not
  recognise), **Settings → Applications** (remove OAuth apps and GitHub
  Apps she no longer uses), and **Settings → Developer settings →
  Personal access tokens** (delete tokens she does not remember making).
  A token is a password; treat it like one.
- Keep the account email secure too — whoever controls the email can
  reset the GitHub password. Same rules: unique password + 2FA.
- Turn on sign-in/security email notifications and actually read them.
  A "new sign-in" email she did not cause is an alarm, not spam.

## 2. Repository safety — public means public

- A public repository shows **every file and every past version** to the
  whole internet, forever. Deleting a file in a new commit does not
  remove it from history.
- **Never commit:** passwords, API keys, tokens, recovery codes, CNIC or
  bank details, private client files, class invite links, or anything
  with a secret inside. If a file needs a key to work, it does not belong
  in a public Pages site at all — a static page cannot hide a key from
  visitors, because the browser must receive it to use it.
- Keep a `.gitignore` that excludes secret-shaped files before they are
  ever added, for example: `.env`, `*.env`, `credentials*`, `*secret*`,
  `*.pem`, `*.key`, `id_rsa*`, `.DS_Store`, local backup folders.
- **Secret scanning:** on public repositories GitHub scans for known
  secret formats automatically and free; push protection can block a
  push that contains one. Check **Settings → Advanced Security** (menu
  names may vary slightly) and enable what is offered free. This is a
  safety net, not permission to be careless — it does not catch every
  password or private file.
- **If a secret leaks:** revoke/rotate it first at the provider (that is
  what actually stops the damage), then remove it from the repo, then
  consider history rewriting with help — and assume anyone may already
  have copied it. Order matters: rotate before cleaning.
- Only Shahida should have write access. Check **Settings →
  Collaborators**; remove anyone who no longer needs it. Prefer pull
  requests over direct access for helpers.
- **Branch protection / rulesets** are available free for public
  repositories: protect `main` against force-push and deletion, and
  optionally require a pull request before merging. For a solo portfolio
  repo, at minimum block force-push and branch deletion so history
  cannot be silently rewritten. Signed/verified commits are a nice
  extra, not a requirement.
- **No licence file = no permission for others to reuse the code.** For
  portfolio work she wants to keep hers, add no licence and state
  ownership in the README (for example "Designed by Shahida Kaleem").
  Add a licence only when she deliberately wants to allow reuse.
- Beware strangers: fake issues and pull requests with "fix" links,
  download buttons, or requests to run code are a known attack. Never
  run code from an issue/PR, never merge a stranger's PR without reading
  every changed line, and close spam issues without clicking their links.

## 3. GitHub Pages site safety — what the visitor runs

- Pages serves a **static site only**: HTML, CSS, JavaScript, images.
  No server code, no database, no login. Never use a Pages site to
  collect passwords, payments, or personal data.
- **HTTPS:** `*.github.io` sites are served over HTTPS automatically.
  Keep every asset on `https://` or relative paths — an `http://` asset
  is mixed content and may be blocked or tampered with. With a custom
  domain, enable **Settings → Pages → Enforce HTTPS** once the
  certificate is ready.
- **Custom domain (only if she ever buys one):** verify the domain in
  profile Settings → Pages **before** pointing DNS at GitHub, never use
  wildcard DNS records, and if the site is ever removed, delete the DNS
  records too. A forgotten DNS record pointing at GitHub after the repo
  is gone lets a stranger claim her domain — domain takeover.
- **No custom response headers on Pages.** The only header-like tools
  are meta tags in the HTML head:
  - `<meta name="referrer" content="strict-origin-when-cross-origin">`
  - A Content-Security-Policy meta tag can limit where scripts, styles
    and images may load from, but it must be tested: a strict policy
    breaks inline scripts unless they are allowed, and some directives
    (such as frame-ancestors) do not work from a meta tag at all. Add
    CSP only with testing on phone and computer, and prefer a simple
    self-contained page that needs almost no policy.
- **External scripts are borrowed risk.** Best: self-contained page, no
  CDN scripts, no trackers, no analytics she does not need. If a CDN
  script is truly needed: pin an exact version, use the official CDN,
  and add Subresource Integrity (`integrity="sha384-..."` with
  `crossorigin="anonymous"`) so a changed file is refused.
- **XSS basics:** never insert untrusted text with `innerHTML`; use
  `textContent`. No `eval`, no `document.write`, no building code from
  URL parameters. A game score in `localStorage` is fine; personal data
  there is not.
- **No forms collecting data.** A contact button may open WhatsApp or
  email; it must not send visitor data to an unknown server.
- External links open safely: `target="_blank" rel="noopener noreferrer"`.
- **Dependencies:** avoid npm packages for a Pages portfolio page. If a
  project ever has them, commit the lockfile, enable Dependabot alerts
  (free) in Settings → Advanced Security, and review update PRs instead
  of auto-merging blindly.

## 4. Virus and malware hygiene

- Upload only files Shahida made or that passed the quarantine vetting in
  `shahida_digital_safety_and_skill_vetting`. Nothing goes from a
  download straight into a repository.
- A portfolio repo should contain only web files: `.html`, `.css`,
  `.js`, images, `.md`. No executables, installers, APKs, DLLs, macros
  in documents, or archives inside archives. If such a file appears in
  the repo and she did not put it there, treat it as an incident.
- Check file types before upload; a file named like an image but ending
  in an executable extension is a red flag.
- Keep phone and computer updated, use the built-in antivirus/Play
  Protect, install apps only from official stores, and never disable a
  security warning to make something run.
- A single self-contained HTML file with a large inline/base64 bundle
  (common for exported games) is not automatically unsafe, but it is
  hard to audit line by line. Prefer readable source kept in the repo,
  and know exactly which library is bundled and its licence.

## 5. Errors and bugs — publish without breaking the live page

Pre-publish checklist, every time:

1. Keep the last working `index.html` backed up outside GitHub before
   replacing it. Git history is the second backup: every commit can be
   restored, so never force-push over it.
2. Test the new file locally/on the phone first: page opens, no blank
   screen, buttons work, sound starts only after a tap, no console
   errors if a computer is available.
3. Project Pages live under `/repo-name/`, so use **relative paths**
   (`./style.css`, not `/style.css`) or assets will 404.
4. Click every link; check images load; add a friendly `404.html` for
   multi-page sites.
5. Publish, wait a few minutes (Pages caches; a hard refresh or
   private tab shows the new version), then open the live link on the
   phone and play/use it once fully.
6. If the live page broke: restore the last good commit first, fix
   later. Visitors seeing the old working version beats a broken new one.

## 6. Incident response — if something looks wrong

Signs: site content changed without her, unknown commits, new
collaborators, security emails she did not cause, visitors reporting
strange downloads or redirects.

1. From the official GitHub app/site (not a link in a message), change
   the password and confirm 2FA is on.
2. Sign out all sessions; revoke unknown tokens and OAuth apps.
3. Check recent commits and collaborators; remove strangers.
4. Restore the last known-good commit so the live site is clean.
5. Rotate any secret that was in the repo.
6. Tell visitors/clients only verified facts, in plain words; do not
   guess publicly about who did it.
7. Write down what happened and when, so the monthly check can confirm
   it stays fixed.

## 7. Monthly 10-minute safety check

1. Open the live site on the phone; confirm it is hers and works.
2. Repo → recent commits: only changes she recognises.
3. Settings → Collaborators: only people she intends.
4. Settings → Sessions and Applications: nothing unknown.
5. Security tab: no open secret-scanning or Dependabot alerts ignored.
6. Confirm 2FA still on and recovery codes still stored safely.
7. Confirm the backup of the current live `index.html` exists.

## Roman Urdu summary for Shahida

Shahida, GitHub par aap ka game aur portfolio sab ko nazar aata hai,
is liye teen cheezon ki hifazat sab se zaroori hai. Pehle account:
mazboot alag password, 2FA on, aur recovery codes kagaz par mehfooz —
ye codes kisi ko kabhi na dein, chahe koi khud ko GitHub wala hi kyun
na kahe. Doosra repository: is mein kabhi password, API key ya private
file na daalein, kyun ke public repo ki har cheez sab dekh sakte hain
aur delete karne se bhi purani history mein rehti hai. Teesra page:
koi form, tracker ya bahir ki script na lagayein; game apni file ke
andar hi chale to sab se mehfooz hai. Nayi file lagane se pehle purani
working file ka backup rakhein, phone par test karein, phir live link
khol kar khud check karein. Agar kabhi site badli hui lage ya ajnabi
change nazar aaye to foran official app se password badlein, sab
sessions band karein aur mujhe bata dein — hum mil kar purana sahi
version wapas laga denge. Mahine mein ek dafa 10 minute ka check kar
lena kaafi hai: live site, recent changes, collaborators aur 2FA.
