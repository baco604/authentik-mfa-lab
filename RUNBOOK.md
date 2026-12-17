# RUNBOOK: Require MFA at sign-in (TOTP)

Built in a personal lab on Authentik 2026.8.5. Not production.

## What it does

It switches on the MFA validation stage that Authentik already ships (`default-authentication-mfa-validation`) for members of the **MFA Required Users** group, the admin included. Members have to enter a TOTP code from an authenticator app after their password, and a member with no authenticator is enrolled during their first sign-in.

## When to run it

**In this lab:** once, when I switched the stage on. The setting stays in place after that, and every login uses it.

**At a real company:** only after a scheduled change that the people affected have heard about in advance:

- **Users**, so they have an authenticator app installed and know they'll see a QR code at their next sign-in. Otherwise they're surprised mid-login and call the help desk.
- **The help desk**, which will get the "I lost my phone" and "my code doesn't work" tickets. It needs the recovery steps below before the change, not after.
- **Admins and app owners**, because the stage gates every account that uses the login flow, admins included.
- **Whoever approves changes**, because this changes how everyone signs in.

## Before you run it

1. **Make sure the admin is in the group, and remember that it's gated too.** With the policy mode on ALL, only group members get MFA, so `akadmin` has to be a member of MFA Required Users. Then the stage gates the admin like everyone else. The next admin login will require enrollment. The admin's authenticator entry has to be kept safe, because lockout recovery happens in the admin console. If the admin is locked out, there's no way back in from the browser.
2. **Check the flow has only one validation stage.** Under **Flows and Stages > Flows > default-authentication-flow > Stage Bindings**, confirm the order is identification (10), password (20), `default-authentication-mfa-validation` (30), login (100). A second validation stage would ask users for a code twice.
3. **Make sure test users have a password.** The Lab 1 HR sync creates accounts without one, so set it under **Directory > Users > (user) > Set password** before testing.
4. **Write down the lockout recovery steps** (see "If it goes wrong") before switching anything on.

## Steps

1. **Flows and Stages > Stages >** `default-authentication-mfa-validation` **> Edit**.
2. Set **Not configured action** to **Force the user to configure an authenticator**.
3. In **Configuration stages**, move `default-authenticator-totp-setup` to **Selected Stages**.
4. Leave **Device Classes** as they are. They control which devices the stage accepts, not which ones it demands.
5. **Save Changes**.
6. **Directory > Groups:** create **MFA Required Users** and add the users who need MFA, including `akadmin`.
7. **Customization > Policies:** create an expression policy `mfa-required-users` with `return ak_is_group_member(request.user, name="MFA Required Users")`.
8. **Flows and Stages > Flows > default-authentication-flow > Stage Bindings:** expand the binding at order 30 and bind `mfa-required-users` to it.
9. **Edit Binding** on that row and set **Policy engine mode** to **ALL**. The binding already holds a policy Authentik ships that passes for every password login. On ANY, that policy wins and the group check does nothing.

## Run order

**The admin goes first, then the users.**

The admin account is behind the same stage and is also the only way to recover other users. If users enroll first and the admin's enrollment goes wrong, I can't help anyone. So:

1. Sign in as `akadmin`, enroll TOTP, and confirm the code works.
2. Give the admin backup codes too (**Settings > Credentials > MFA Devices > Enroll > Static tokens**) and store them somewhere safe. They're the way back in if the admin's phone is lost.
3. Then test with a regular user in a private window.

## How you know it worked

- **A user with no device** signs in with their password and gets stopped by a QR code before reaching the user interface. They didn't navigate there; the flow sent them. Once they scan it and enter the 6-digit code, they're signed in.
- **Under Directory > Users > (user) > Credentials / Tokens > MFA Authenticators**, the user now has a device named **TOTP Authenticator**, with the date it was created and last used.
- **A user outside the group** signs in with a password only. There's no MFA prompt.
- **At the next login**, there's no QR code. After the password, the stage asks for a code from the enrolled device. A password alone no longer gets the user in.

## If it goes wrong

**A user lost their phone:**

1. **Verify it's really them before changing anything.** Resetting MFA lets whoever has the password enroll a new device, and that's exactly what an attacker calling the help desk wants. In a company, I'd call them back on a phone number already on file (not one they give on the call), or have their manager confirm the request through a known channel. I'd also log the ticket.
2. Go to **Directory > Users > (user) > Credentials / Tokens > MFA Authenticators**, select the lost device, and **Delete**.
3. At their next sign-in, Authentik takes their password and walks them through TOTP enrollment again.
4. Confirm a new **TOTP Authenticator** shows under their MFA Authenticators.

**"Code does not match":** usually clock drift on the phone. Turn on automatic date and time and try the next code. The QR code stays valid.

**The save is refused:** the TOTP setup stage didn't make it into **Selected Stages**. Move it across and save again.

**Everyone still gets MFA, including users outside the group:** the order-30 binding is on **ANY**. Set it to **ALL**.

## Known limits

- **TOTP isn't phishing-resistant.** A fake login page can capture the code and replay it within its 30-second window. Security keys and passkeys (WebAuthn) are, but they need HTTPS, which this lab doesn't have.
- **The lab runs on HTTP.** Production should always use HTTPS.
