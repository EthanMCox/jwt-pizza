# JWT Pizza Penetration Test Report

## Peers

- **Peer 1:** Ethan Cox
- **Peer 2:** Haylee Crow

---

## Self Attacks

### Peer 1 (Ethan Cox) — self attack

_Target: https://pizza.ethancox.click / https://pizza-service.ethancox.click_

#### Attack 1 — Franchise deletion by a non-admin user

| Item | Result |
| --- | --- |
| Date | December 5, 2026 |
| Target | https://pizza-service.ethancox.click (`DELETE /api/franchise/:franchiseId`) |
| Classification | Broken Access Control |
| Severity | 3 — High |
| Description | Using a standard **diner** account's JWT, sent `DELETE /api/franchise/:franchiseId`. The route performs no admin-role check and responded `200 {"message":"franchise deleted"}`. Confirmed end-to-end: created a throwaway franchise `pentest-victim` as admin, deleted it with the diner token, and a follow-up listing confirmed it was gone while the real `pizzaPocket` franchise was untouched. Any authenticated user can destroy any or all franchises (and their stores). |
| Images | ![Diner token deleting a franchise returns 200 franchise deleted](images/attack1-franchise-delete.png)<br>![Same diner token on GET /api/user/me showing role diner](images/attack1-proof-diner-identity.png) |
| Corrections | Add `isRole(Role.Admin)` enforcement to the delete-franchise route so non-admins receive `403`. |

#### Attack 2 — SQL injection in the user-update endpoint

| Item | Result |
| --- | --- |
| Date | December 5, 2026 |
| Target | https://pizza-service.ethancox.click (`PUT /api/user/:userId`) |
| Classification | Injection |
| Severity | 3 — High |
| Description | Submitted an `email` value containing a single quote to `PUT /api/user/:userId`. The server returned `500` with a MySQL syntax error (`...near 'inj@jwt.com' WHERE id=6`), proving the email is concatenated directly into the `UPDATE` statement (`database.js` `updateUser`) instead of parameterized. An attacker can rewrite the `SET`/`WHERE` clauses to change another user's credentials (admin account takeover) or exfiltrate data. The application's seven other input-to-database sinks were tested and found correctly parameterized — this one function is the exception. |
| Images | ![updateUser returns a 500 MySQL syntax error](images/attack2-sqli-updateuser.png) |
| Corrections | Rewrite `updateUser` to use parameterized queries (`?` placeholders) like the rest of the data layer. |

#### Attack 3 — Brute force / no rate limiting on login

| Item | Result |
| --- | --- |
| Date | December 5, 2026 |
| Target | https://pizza-service.ethancox.click (`PUT /api/auth`) |
| Classification | Identification and Authentication Failures |
| Severity | 3 — High |
| Description | Fired a rapid burst of login attempts against `a@jwt.com` using a common-password wordlist (via Burp Intruder / scripted requests). No request was throttled (no `429`) and the account never locked out; the correct password (`admin`) returned `200` with a valid admin token even as the last request in the burst. Combined with the weak default admin credential, an attacker gains administrator access in seconds. |
| Images | ![Burp Logger showing many 404 login attempts and one 200 for the admin password](images/attack3-bruteforce.png) |
| Corrections | Add rate limiting / temporary account lockout on `/api/auth` (e.g., `express-rate-limit`) and require a strong admin password. |

#### Attack 4 — Client-controlled order price

| Item | Result |
| --- | --- |
| Date | December 5, 2026 |
| Target | https://pizza-service.ethancox.click (`POST /api/order`) |
| Classification | Insecure Design |
| Severity | 2 — Medium |
| Description | As a diner, placed orders with an arbitrary `price` field. The server accepted the client-supplied price without validating it against the menu: a Veggie (menu price 0.0038) was ordered for `0`, and a Charred Leopard (menu price 0.0099) for `0.0001`. Both returned `200` and the pizza factory issued fulfillment JWTs encoding the manipulated prices. A customer can set their own price, including free. |
| Images | ![Order for Charred Leopard accepted at a client-set price of 0.0001](images/attack4-price-manipulation.png) |
| Corrections | Ignore the client-supplied `price`; look up each item's price server-side from the menu using its `menuId`. |

#### Attack 5 — CORS misconfiguration (arbitrary origin trusted)

| Item | Result |
| --- | --- |
| Date | December 5, 2026 |
| Target | https://pizza-service.ethancox.click (CORS preflight on `OPTIONS /api/auth`; behavior applies to all endpoints) |
| Classification | Broken Access Control (CORS misconfiguration) |
| Severity | 1 — Low |
| Description | Sent a CORS preflight (`OPTIONS /api/auth`) with a forged `Origin: https://evil.com`. The server reflected the attacker-controlled origin back in `Access-Control-Allow-Origin: https://evil.com` together with `Access-Control-Allow-Credentials: true`, showing it trusts any origin rather than enforcing an allowlist. Real-world impact is limited on this application because authentication is carried as a `Bearer` token in the `Authorization` header (not a cookie), so a cross-origin page has no ambient credential to abuse — but reflecting arbitrary origins with credentials enabled is still an incorrect and unnecessary configuration. |
| Images | ![CORS preflight reflecting Origin evil.com with Access-Control-Allow-Credentials true](images/attack5-cors.png) |
| Corrections | Replace origin reflection with a fixed allowlist containing only the known frontend origin (`https://pizza.ethancox.click`), emitting CORS headers only for allowed origins. |

### Peer 2 (Haylee Crow) — self attack

_Target: [partner deployment]_

#### Attack 1

| Item | Result |
| --- | --- |
| Date | |
| Target | |
| Classification | |
| Severity | |
| Description | |
| Images | |
| Corrections | |

#### Attack 2

| Item | Result |
| --- | --- |
| Date | |
| Target | |
| Classification | |
| Severity | |
| Description | |
| Images | |
| Corrections | |

#### Attack 3

| Item | Result |
| --- | --- |
| Date | |
| Target | |
| Classification | |
| Severity | |
| Description | |
| Images | |
| Corrections | |

#### Attack 4

| Item | Result |
| --- | --- |
| Date | |
| Target | |
| Classification | |
| Severity | |
| Description | |
| Images | |
| Corrections | |

#### Attack 5

| Item | Result |
| --- | --- |
| Date | |
| Target | |
| Classification | |
| Severity | |
| Description | |
| Images | |
| Corrections | |

---

## Peer Attacks

### Peer 1 (Ethan Cox) attacks on Peer 2 (Haylee Crow)

_Target: [partner deployment]_

#### Attack 1

| Item | Result |
| --- | --- |
| Date | |
| Target | |
| Classification | |
| Severity | |
| Description | |
| Images | |
| Corrections | |

#### Attack 2

| Item | Result |
| --- | --- |
| Date | |
| Target | |
| Classification | |
| Severity | |
| Description | |
| Images | |
| Corrections | |

#### Attack 3

| Item | Result |
| --- | --- |
| Date | |
| Target | |
| Classification | |
| Severity | |
| Description | |
| Images | |
| Corrections | |

#### Attack 4

| Item | Result |
| --- | --- |
| Date | |
| Target | |
| Classification | |
| Severity | |
| Description | |
| Images | |
| Corrections | |

#### Attack 5

| Item | Result |
| --- | --- |
| Date | |
| Target | |
| Classification | |
| Severity | |
| Description | |
| Images | |
| Corrections | |

### Peer 2 (Haylee Crow) attacks on Peer 1 (Ethan Cox)

_Target: https://pizza.ethancox.click / https://pizza-service.ethancox.click_

#### Attack 1

| Item | Result |
| --- | --- |
| Date | |
| Target | |
| Classification | |
| Severity | |
| Description | |
| Images | |
| Corrections | |

#### Attack 2

| Item | Result |
| --- | --- |
| Date | |
| Target | |
| Classification | |
| Severity | |
| Description | |
| Images | |
| Corrections | |

#### Attack 3

| Item | Result |
| --- | --- |
| Date | |
| Target | |
| Classification | |
| Severity | |
| Description | |
| Images | |
| Corrections | |

#### Attack 4

| Item | Result |
| --- | --- |
| Date | |
| Target | |
| Classification | |
| Severity | |
| Description | |
| Images | |
| Corrections | |

#### Attack 5

| Item | Result |
| --- | --- |
| Date | |
| Target | |
| Classification | |
| Severity | |
| Description | |
| Images | |
| Corrections | |

---

## Combined Summary of Learnings

_[Written jointly by both peers.]_

---

## Star Rating

_Submitted for the partner in the Pizza Factory._
