# Exposed Admin Panel Due to Missing Authentication — Particle Health

> Responsible-disclosure write-up. The issue described below was reported through HackerOne and has since been marked **Resolved** by the program.

## Summary

During security research, I identified that the Particle Health administrative page at the endpoint below could be loaded without an authenticated session:

- **Affected host:** `admin.particlehealth.com`
- **Affected path:** `/projects.html`
- **URL:** https://admin.particlehealth.com/projects.html
- **Category:** Broken Access Control / Missing Authentication Enforcement
- **CWE:** [CWE-306 — Missing Authentication for Critical Function](https://cwe.mitre.org/data/definitions/306.html)
- **HackerOne report:** `3423964`
- **Researcher:** `el3antably`

An unauthenticated browser session received an HTTP `200 OK` response and rendered the administrative page.

## Reproduction

1. Open a fresh private/incognito browser window with no authenticated Particle Health session.
2. Visit https://admin.particlehealth.com/projects.html.
3. Observe that the page responds with HTTP `200 OK` and renders the interface without redirecting to a login page.

This reproduction demonstrates that the administrative page itself was reachable without authentication. It does **not** demonstrate access to protected records or administrative capabilities.

## Confirmed impact and limitations

During program validation on **November 25, 2025**, Particle Health stated that the exposed configuration pages:

- Rendered static templates with empty data.
- Did not permit administrative actions.
- Did not allow data modification or deletion through the exposed pages.

Accordingly, the confirmed impact was limited to unauthenticated access to the administrative interface/template. This write-up does not claim that sensitive records, credentials, or working administrative functions were exposed.

The program adjusted the report severity to **Low** and moved it to **Triaged**.

## Responsible disclosure timeline

| Date | Event |
|---|---|
| November 12, 2025 | Report submitted through HackerOne. |
| November 17, 2025 | Passed preliminary analyst review. |
| November 19, 2025 | Moved to Pending Program Review. |
| November 25, 2025 | Program confirmed the pages were static templates with empty data and no available administrative actions; severity was adjusted to Low and the report was triaged. |
| May 15, 2026 | Report closed as **Resolved**. Particle Health stated that it would take the page down as a result of the report. |

## Remediation recommendations

- Require authentication for every administrative route, including directly addressable page URLs.
- Enforce authorization on the server/API, not only in frontend code.
- Redirect unauthenticated visitors to the authentication flow.
- Ensure that API endpoints independently verify both authentication and authorization.
- Add regression tests covering direct unauthenticated requests to administrative routes.

## Evidence

The original HackerOne submission included a screenshot demonstrating the unauthenticated page load. The screenshot is not mirrored in this repository.

**HackerOne report ID:** `3423964`  
**Researcher handle:** `el3antably`  
**Final status:** Resolved  
**Final severity:** Low

## Disclosure note

This report summarizes the behavior and disposition communicated through the HackerOne disclosure process. It is published for educational and portfolio documentation purposes. The affected service should not be retested without explicit authorization.

---

*Responsible disclosure matters: document what was actually verified, distinguish confirmed impact from potential impact, and respect program disclosure rules.*
