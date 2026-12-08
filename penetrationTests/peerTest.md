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
| Images | ![Diner token deleting a franchise returns 200 franchise deleted](images/peer1-self-attack1-franchise-delete.png)<br>![Same diner token on GET /api/user/me showing role diner](images/peer1-self-attack1-diner-identity.png) |
| Corrections | Added an `isRole(Role.Admin)` check at the top of the delete-franchise route (`franchiseRouter.js`); non-admins now receive `403 "unable to delete a franchise"` before any deletion occurs. Verified live: a diner token now returns `403`. |

#### Attack 2 — SQL injection in the user-update endpoint

| Item | Result |
| --- | --- |
| Date | December 5, 2026 |
| Target | https://pizza-service.ethancox.click (`PUT /api/user/:userId`) |
| Classification | Injection |
| Severity | 3 — High |
| Description | Submitted an `email` value containing a single quote to `PUT /api/user/:userId`. The server returned `500` with a MySQL syntax error (`...near 'inj@jwt.com' WHERE id=6`), proving the email is concatenated directly into the `UPDATE` statement (`database.js` `updateUser`) instead of parameterized. An attacker can rewrite the `SET`/`WHERE` clauses to change another user's credentials (admin account takeover) or exfiltrate data. The application's seven other input-to-database sinks were tested and found correctly parameterized — this one function is the exception. |
| Images | ![updateUser returns a 500 MySQL syntax error](images/peer1-self-attack2-sqli-updateuser.png) |
| Corrections | Rewrote `updateUser` (`database.js`) to build the `UPDATE` with `?` placeholders and a bound-parameter array instead of string interpolation, matching the rest of the data layer. Verified live: the single-quote payload now returns `200` with the value stored literally and no SQL error. |

#### Attack 3 — Brute force / no rate limiting on login

| Item | Result |
| --- | --- |
| Date | December 5, 2026 |
| Target | https://pizza-service.ethancox.click (`PUT /api/auth`) |
| Classification | Identification and Authentication Failures |
| Severity | 3 — High |
| Description | Fired a rapid burst of login attempts against `a@jwt.com` using a common-password wordlist (via Burp Intruder / scripted requests). No request was throttled (no `429`) and the account never locked out; the correct password (`admin`) returned `200` with a valid admin token even as the last request in the burst. Combined with the weak default admin credential, an attacker gains administrator access in seconds. |
| Images | ![Burp Logger showing many 404 login attempts and one 200 for the admin password](images/peer1-self-attack3-bruteforce.png) |
| Corrections | Added rate limiting on `/api/auth` using `express-rate-limit` (10 requests per IP per 15-minute window, applied to both login and registration); over-limit requests now receive `429`. Per-account lockout and a password-strength policy were considered but not implemented. Verified live: the burst now returns `429` after the limit. |

#### Attack 4 — Client-controlled order price

| Item | Result |
| --- | --- |
| Date | December 5, 2026 |
| Target | https://pizza-service.ethancox.click (`POST /api/order`) |
| Classification | Insecure Design |
| Severity | 2 — Medium |
| Description | As a diner, placed orders with an arbitrary `price` field. The server accepted the client-supplied price without validating it against the menu: a Veggie (menu price 0.0038) was ordered for `0`, and a Charred Leopard (menu price 0.0099) for `0.0001`. Both returned `200` and the pizza factory issued fulfillment JWTs encoding the manipulated prices. A customer can set their own price, including free. |
| Images | ![Order for Charred Leopard accepted at a client-set price of 0.0001](images/peer1-self-attack4-price-manipulation.png) |
| Corrections | Changed order creation (`addDinerOrder` in `database.js`) to ignore the client-supplied `price` and look up each item's price server-side from the `menu` table by `menuId`, storing and returning that value. Verified live: an order sent with `price: 0.0001` was recorded at the real menu price `0.0038`. |

#### Attack 5 — CORS misconfiguration (arbitrary origin trusted)

| Item | Result |
| --- | --- |
| Date | December 5, 2026 |
| Target | https://pizza-service.ethancox.click (CORS preflight on `OPTIONS /api/auth`; behavior applies to all endpoints) |
| Classification | Broken Access Control (CORS misconfiguration) |
| Severity | 1 — Low |
| Description | Sent a CORS preflight (`OPTIONS /api/auth`) with a forged `Origin: https://evil.com`. The server reflected the attacker-controlled origin back in `Access-Control-Allow-Origin: https://evil.com` together with `Access-Control-Allow-Credentials: true`, showing it trusts any origin rather than enforcing an allowlist. Real-world impact is limited on this application because authentication is carried as a `Bearer` token in the `Authorization` header (not a cookie), so a cross-origin page has no ambient credential to abuse — but reflecting arbitrary origins with credentials enabled is still an incorrect and unnecessary configuration. |
| Images | ![CORS preflight reflecting Origin evil.com with Access-Control-Allow-Credentials true](images/peer1-self-attack5-cors.png) |
| Corrections | Replaced origin reflection (`service.js`) with a fixed allowlist (`https://pizza.ethancox.click` plus `http://localhost:5173` for local development); `Access-Control-Allow-Origin` and `Access-Control-Allow-Credentials` are now emitted only when the request origin is on the allowlist. Verified live: a forged `evil.com` origin is no longer reflected, while the real frontend origin still works. |

### Peer 2 (Haylee Crow) — self attack

_Target: pizza.habitstracker.click / pizza-service.habitstracker.click_

#### Attack 1

| Item           | Result                                                            |
| -------------- | ----------------------------------------------------------------- |
| Date           | 12 - 5 - 2026                                                     |
| Target         | pizza.habitstracker.click                                         |
| Classification | Broken Access Control                                             |
| Severity       | 3                                                                 |
| Description    | Curl command to service allowed me to login without a password    |
| Images         | ![Screenshot of terminal with curl command and output](peer2-self-attack1-nopassword-login.png) |
| Corrections    | Make a null password fail getUser in backend                      |

#### Attack 2

| Item           | Result                                                                                                                                               |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| Date           | 12 - 7 - 2026                                                                                                                                        |
| Target         | pizza.habitstracker.click                                                                                                                            |
| Classification | Broken Access Control                                                                                                                                |
| Severity       | 3                                                                                                                                                    |
| Description    | Unauthenticated users can query the service and delete a franchise if they know the franchise id (which they can also obtain without authentication) |
| Images         | ![Terminal showing the franchise was deleted when unauthenticated](peer2-self-attack2-franchise-delete.png)                                                                      |
| Corrections    | Added auth check to delete franchise call in service                                                                                                 |

#### Attack 3

| Item           | Result                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Date           | 12 - 7 - 2026                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Target         | pizza.habitstracker.click                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Classification | Injection                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Severity       | 3                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Description    | The update-user endpoint built its SQL `UPDATE` statement by splicing the submitted name and email directly into the query text instead of using parameters. Logged in as my own account and editing only my own name field, I set it to a value ending in `' WHERE id=<victim id> -- `, which closed the string early, replaced the query's `WHERE` clause with the victim's id, and commented out the rest. The request still targeted my own account's endpoint and returned success, but it silently overwrote the victim test account's name and email instead of mine. |
| Images         | ![Victim account's name and email overwritten by an edit submitted against my own account](peer2-self-attack3-sqli-victim-overwrite.png)                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Corrections    | Rewrote the query to use parameterized placeholders (`?`) for every value, including the id in the `WHERE` clause, instead of concatenating them into the SQL string.                                                                                                                                                                                                                                                                                                                                                                                                        |

#### Attack 4

| Item           | Result                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Date           | 12 - 7 - 2026                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Target         | pizza.habitstracker.click                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Classification | Broken Access Control                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| Severity       | 2                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Description    | The create-order endpoint trusted the `price` sent by the client for each pizza instead of looking up the real menu price. After placing a normal order through the website, I copied the order request from DevTools, edited the `price` field in each item down to 0.0001, and resent it from the Console with my real auth token. The server accepted it and created the order at the fabricated price, letting a diner pay almost nothing for any pizza. |
| Images         | ![Console showing the resent order request with a tampered price and the server's success response confirming the order at that price](peer2-self-attack4-price-tamper.png)                                                                                                                                                                                                                                                                                                          |
| Corrections    | `addDinerOrder` now looks up each item's real price from the menu table by its menuId and uses that instead of the price supplied in the request; the client-sent price is no longer read or stored.                                                                                                                                                                                                                                                         |

#### Attack 5

| Item           | Result                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Date           | 12 - 7 - 2026                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Target         | pizza.habitstracker.click                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Classification | Broken Access Control                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| Severity       | 2                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Description    | The user table had no uniqueness constraint on email. I registered an attacker account, then a second, victim account with a different email. Logged in as the attacker, I used Edit user to change the attacker's own email to the victim's exact email, creating two accounts sharing one address. I then tried logging in with the victim's email and the victim's real, correct password and was rejected with "unknown user" — the login lookup only ever matched the attacker's row, locking the real victim out of their own account using fully correct credentials. |
| Images         | ![Login attempt with the victim's correct email and password rejected as "unknown user" after the attacker set their own email to match it](peer2-self-attack5-email-lockout.png)                                                                                                                                                                                                                                                                                                                                                                                                                     |
| Corrections    | Added a UNIQUE constraint on user.email (applied to existing databases via a startup migration), and addUser/updateUser now catch the resulting duplicate-key error and return a clean "email already in use" message instead of letting a second account ever claim an email already in use.                                                                                                                                                                                                                                                                                |

---

## Peer Attacks

### Peer 1 (Ethan Cox) attacks on Peer 2 (Haylee Crow)

_Target: pizza.habitstracker.click / pizza-service.habitstracker.click_

#### Attack 1 — Broken access control sweep

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | https://pizza-service.habitstracker.click (franchise / store / menu / user routes) |
| Classification | Broken Access Control |
| Severity | 0 — Unsuccessful (mitigated) |
| Description | Using a standard diner token, attempted privileged actions against non-existent IDs: delete franchise, create franchise, add menu item, create and delete store, and delete/update another user. All returned `403` (`"unable to ..."` / `"unauthorized"`), confirming server-side admin/role checks are enforced on every mutating route. (Secondary finding: the `403` error bodies still return full Node stack traces and `/usr/src/app/...` file paths — see the Combined Summary of Learnings.) |
| Images | ![Diner token blocked with 403 across all privileged endpoints](images/peer1-attack1-accesscontrol.png) |
| Corrections | None required — authorization is correctly enforced. |

#### Attack 2 — Client-controlled order price

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | https://pizza-service.habitstracker.click (`POST /api/order`) |
| Classification | Insecure Design |
| Severity | 0 — Unsuccessful (mitigated) |
| Description | As a diner, placed orders carrying an arbitrary `price` field (`0.0001`, then `-5`). The server ignored the client-supplied value and recorded both orders at the real menu price `0.0038`, confirming the price is resolved server-side from the menu by `menuId`. |
| Images | ![Order sent with price 0.0001 recorded at the real menu price 0.0038](images/peer1-attack2-price.png) |
| Corrections | None required — price is resolved server-side. |

#### Attack 3 — CORS misconfiguration (arbitrary origin trusted)

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | https://pizza-service.habitstracker.click (behavior applies to all endpoints) |
| Classification | Broken Access Control (CORS misconfiguration) |
| Severity | 1 — Low |
| Description | Sent a request carrying a forged `Origin: https://evil.com`. The server reflected it back in `Access-Control-Allow-Origin: https://evil.com` together with `Access-Control-Allow-Credentials: true`, confirming it trusts any origin rather than enforcing an allowlist. As on our own deployment, real-world impact is limited because authentication is a `Bearer` token in the `Authorization` header (not a cookie), so a cross-origin page has no ambient credential to abuse — but reflecting arbitrary origins with credentials enabled is still incorrect. |
| Images | ![Server reflecting Origin evil.com with Access-Control-Allow-Credentials true](images/peer1-attack3-cors.png) |
| Corrections | Replace origin reflection with a fixed allowlist of known frontend origins (e.g. `https://pizza.habitstracker.click`); emit CORS headers, including credentials, only for allowed origins. |

#### Attack 4 — Brute force / no rate limiting on login

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | https://pizza-service.habitstracker.click (`PUT /api/auth`) |
| Classification | Identification and Authentication Failures |
| Severity | 3 — High |
| Description | Fired 16 rapid login attempts against `a@jwt.com` with wrong passwords. Every request was processed (all returned `404 "unknown user"`) and none was throttled — zero `429` responses and no lockout — confirming there is no rate limiting on the authentication endpoint. An attacker can run an unrestricted credential brute force; combined with the seeded default admin credential this leads to administrator takeover. We demonstrated the absence of throttling without attempting the real admin password. |
| Images | ![16 rapid login attempts, all 404 and no 429 rate limiting](images/peer1-attack4-bruteforce.png) |
| Corrections | Add rate limiting on `/api/auth` (e.g. `express-rate-limit`), and consider per-account lockout and a password-strength policy. |

#### Attack 5 — SQL injection sweep

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | https://pizza-service.habitstracker.click (all diner-reachable DB inputs) |
| Classification | Injection |
| Severity | 0 — Unsuccessful (mitigated) |
| Description | Injected a single quote into every database input reachable with a diner token: the franchise `name` filter (`GET /api/franchise?name='`), `updateUser` email and name, the order item `description`, and the login email. All were handled safely — the quote was stored or compared literally and the update returned `200` with no SQL error — indicating parameterized queries throughout. The admin-only sinks (user-list filter, createFranchise, createStore, addMenuItem) require an admin token and were not reachable for testing. (Secondary findings: her `updateUser` adds an email-uniqueness check that returns `409`, and the `500` from `GET /api/order?page='` is a numeric-coercion bug, not injection — both error bodies also leak stack traces, see the Combined Summary.) |
| Images | ![updateUser stores the single-quote value literally and returns 200, no SQL error](images/peer1-attack5-sqli.png) |
| Corrections | None required — inputs are parameterized. |

### Peer 2 (Haylee Crow) attacks on Peer 1 (Ethan Cox)

_Target: https://pizza.ethancox.click / https://pizza-service.ethancox.click_

#### Attack 1

| Item | Result |
| --- | --- |
| Date | 12 - 7 - 2026 |
| Target | pizza.ethancox.click |
| Classification | Security Misconfiguration (default credentials left in place) |
| Severity | 3 |
| Description | Tried the default seeded admin credential (`a@jwt.com` / `admin`) against the login form to see whether it had been changed after deployment. It had not — the login succeeded and returned a valid admin token, giving full administrative access to the site: creating and deleting franchises and stores, adding and editing menu items, and listing and deleting any user. |
| Images | ![Admin login succeeding with the default seeded credential a@jwt.com / admin](peer2-peer-attack1-admin-default-creds.png) |
| Corrections | Change or remove the default admin account's password before (or immediately after) deploying to production. |

#### Attack 2

| Item | Result |
| --- | --- |
| Date | 12 - 7 - 2026 |
| Target | pizza.ethancox.click |
| Classification | Identification and Authentication Failures |
| Severity | 3 |
| Description | Sent `PUT /api/auth` with `{"email":"a@jwt.com"}` and no `password` field at all. The server returned a valid admin token without ever checking a credential. This is a separate bug from Attack 1: it doesn't depend on the admin password being left at its default — the login endpoint skips the password check entirely whenever the request omits it, so it would still log in as admin even if the real password had been changed to something strong. |
| Images | ![Admin login succeeding via PUT /api/auth with no password field sent](peer2-peer-attack2-nopassword-admin.png) |
| Corrections | Reject any login request that omits the password, and always run the credential check (e.g. bcrypt.compare) rather than skipping it when the field is absent. |

#### Attack 3

| Item | Result |
| --- | --- |
| Date | 12 - 7 - 2026 |
| Target | pizza-service.ethancox.click (`DELETE /api/franchise/:franchiseId`) |
| Classification | Broken Access Control (attempted) |
| Severity | 0 — Unsuccessful |
| Description | Created a disposable franchise using an authenticated admin session, logged out, then sent `DELETE /api/franchise/:franchiseId` for it with no `Authorization` header at all. The server correctly rejected it with `{"message":"unauthorized"}`, confirming the route requires authentication. This is a different claim than Ethan's own documented Attack 1 (franchise deletion by an authenticated non-admin diner) — this test checked whether the route could be reached with zero credentials, and it could not. |
| Images | ![Public franchise listing confirming the target franchise's id, followed by an unauthenticated DELETE request rejected as unauthorized](peer2-peer-attack3-franchise-unauthorized.png) |
| Corrections | None needed for this specific gap — the route already enforces authentication. |

#### Attack 4

| Item | Result |
| --- | --- |
| Date | 12 - 7 - 2026 |
| Target | pizza-service.ethancox.click (`POST /api/order`) |
| Classification | Insecure Design (attempted) |
| Severity | 0 — Unsuccessful |
| Description | Placed a normal order through the site, then resent a copy of the order request from the Console with the Pepperoni item's `price` changed to `0.0001`. The server accepted the request and created the order, but the returned order object showed `price: 0.0042` for that item — the real menu price — meaning the server looked up the price itself rather than trusting the client-supplied value. The attempted price tampering had no effect. |
| Images | ![Console showing a request sending price 0.0001 but the server's response returning the real menu price 0.0042](peer2-peer-attack4-price-unsuccessful.png) |
| Corrections | None needed for this specific gap — the server already derives item prices from the menu rather than the client. |
| Corrections | |

#### Attack 5

| Item | Result |
| --- | --- |
| Date | 12 - 7 - 2026 |
| Target | pizza.ethancox.click (`PUT /api/user/:userId`, `PUT /api/auth`) |
| Classification | Identification and Authentication Failures |
| Severity | 2 |
| Description | The user table had no uniqueness constraint on email. Registered an attacker account, then a separate victim account with a different email and password. Logged in as the attacker and used Edit user to change the attacker's own email to the victim's exact email, creating two accounts sharing one address. Then tried logging in with the victim's email and the victim's real, correct password and was rejected with "unknown user" — the login lookup only ever matched the attacker's row, locking the real victim out of their own account despite entering fully correct credentials. |
| Images | ![Login attempt with the victim's correct email and password rejected as "unknown user" after the attacker set their own email to match it](peer2-peer-attack5-email-lockout.png) |
| Corrections | Add a UNIQUE constraint on user.email, and have the registration/update endpoints catch the resulting duplicate-key error and return a clean "email already in use" message instead of ever letting a second account claim an email already in use. |

---

## Combined Summary of Learnings

One of the things we noticed was that authentication was the biggest weak point in our attack and had the most holes in it. Trying to break our applications with more complicated methods was useful, but if you can get admin access or otherwise exploit authentication, then you can do a lot of damage to an application that sidesteps any other protections you might have. Doing the self and peer attacks was useful because it gave us another pair of eyes into our respective applications and forced us to think more about what an attacker would do if they were trying to break into an application, which is a different perspective than the normal software engineering mindset. Another thing that stuck out to us was that we each corrected certain things in our application but unsuccessfully protected other parts, so having a second person try to break it revealed vulnerabilities that one person alone would not have found. This emphasized the importance of having more than one pair of eyes on an application. Just as it is useful to have multiple layers of protection on an application, it is helpful to have multiple human layers protecting an application. 

