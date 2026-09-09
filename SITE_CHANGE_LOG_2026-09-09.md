# Site change record — 2026-09-09

Site: LSMF project website (Cloudflare Pages project `lsmf-website`,
planned production domain `lsmf.jessiehink.ca`).
Author: Abacus AI Agent, acting for the site owner. Record created before
publishing; every change below was verified against the LSMF claim matrix
(`project-review/SECTION4_CLAIM_MATRIX.md`), the public README, and the
recorded VM-evidence rows in the LSMF repository (public at
github.com/jessMyself/LSMF).

## Purpose of this change set

Correct the September 7 content refresh so every statement matches the
repository's verified state of 2026-09-09, after the LSMF repository became
public with CI and CodeQL green.

## Changes (index.html)

1. Hero action: replaced the placeholder
   `<span ... aria-disabled="true">GitHub repository coming soon</span>` with
   a real link, "Browse the source", to https://github.com/jessMyself/LSMF.
   The repository is public and anonymous access was verified before this
   change.
2. Status card: heading changed to "Verified on one disposable Ubuntu row";
   paragraph now states recorded VM rows cover the packaged helper on Ubuntu
   24.04.4 amd64 disposable clones and that NO binary from the current source
   archive is published as VM-verified. Removed the claim that "the current
   package passed bounded testing", which the claim matrix does not support
   for the current archive's package.
3. Evidence ledger:
   - "225 / 225 Python tests passed" -> "226 / 226 (CI, 2026-09-09)".
   - Removed "Identical: final deterministic rebuild and VM-tested package"
     (unsubstantiated for the current archive); replaced with the recorded
     scenario list: disconnect, concurrency, crash-recovery, reboot, and
     Polkit prompt-matrix passes on a disposable Ubuntu clone.
4. Evidence card: rewrote the paragraph to "the recorded package row covered
   exact artifact hashing, offline install and reinstall, ordinary-user Qt
   startup, root refusal, headless-caller rejection, uninstall, clean
   shutdown, and powered-off disk integrity"; scope line now says evidence
   does not transfer to a changed artifact. Removed the artifact SHA-256
   `198e7b81...` (could not be verified against any recorded row) and changed
   "Last verified: September 7, 2026" to "Last recorded: September 9, 2026".
5. Limitations list: replaced "Mutable Qt cancellation is disabled because a
   same-connection terminal-ordering defect remains unresolved" with the
   verified statement that any running request (audit, verification, apply,
   or rollback) can be cancelled from the desktop, with cancellation
   delivered on the helper's own connection (re-enabled in LSMF commit
   b056b8b after the recorded VM evidence).
6. Contribute section: reworded future-tense "when the repository opens"
   copy to the present state (the repository is public), and replaced the
   "Private while final release checks complete" repository-status line with
   a link to github.com/jessMyself/LSMF plus the security-policy note.

## Verification performed before publishing

- Every claim cross-checked against the claim matrix and README of
  github.com/jessMyself/LSMF at commit d2690f6.
- No analytics, cookies, trackers, remote fonts, or third-party runtime
  requests added; site remains static.
- HTML structure and accessibility attributes preserved (one disabled span
  became a real link; heading text updated in place).
- No internal handoffs, private paths, personal data, or credentials added.

## Files changed

- index.html
- SITE_CHANGE_LOG_2026-09-09.md (this record, new file)

---

## Change set: footer author link (same day, second change)

Purpose: link the LSMF site footer to the owner's personal site
(https://jessiehink.ca) to complete cross-site linking after the DNS
reconciliation (lsmf.jessiehink.ca CNAME corrected to lsmf-website.pages.dev
on 2026-09-09).

## Changes

- index.html: added footer line "Created and maintained by Jessie Hink" with
  a link to https://jessiehink.ca. Wording states authorship only; LSMF is a
  solo-maintained project, so "cofounder" wording was deliberately avoided to
  keep every public claim exact.
- .gitignore: added `.wrangler/` (local deployment state must not be tracked).

## Verification performed before publishing

- No analytics, cookies, trackers, remote fonts, or third-party runtime
  requests added; site remains static.
- No internal handoffs, private paths, personal data, or credentials added.
- Live check after deploy: https://lsmf.jessiehink.ca/ footer contains the
  jessiehink.ca link.

## Files changed

- index.html
- .gitignore
- SITE_CHANGE_LOG_2026-09-09.md (this record)
