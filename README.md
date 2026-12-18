# authentik-mfa-lab: Enforcing MFA at Sign-In

Turning on TOTP multi-factor authentication in an identity provider (Authentik) for a group of users that includes the admin, with enrollment built into the first sign-in and a tested way to recover a locked-out user.

**Where I built it:** In a personal lab environment, not in production.

## What it does

| What I set up | What it changes |
|---|---|
| Switched on the MFA stage Authentik ships | Members of the MFA Required Users group, the admin included, need a TOTP code after their password. |
| Forced enrollment inside the login | A user with no authenticator is stopped at a QR code and enrolled before they get in. There's no separate enrollment link to send. |
| Lockout recovery from the admin console | Deleting a user's lost device sends them back through enrollment at their next sign-in. |
| (Optional) Backup codes | Users, the admin included, can enroll one-time recovery codes in case they lose their phone. |
| Conditional MFA by group | An expression policy on the MFA stage's binding limits MFA to members of MFA Required Users. |

## What it runs on

- **Authentik 2026.8.5:** the identity provider.
- **The user accounts from [jml-lab](https://github.com/baco604/jml-lab):** the HR sync from Lab 1 creates the accounts, and this lab puts MFA in front of them.
- **An authenticator app:** Google Authenticator, Microsoft Authenticator, or Authy.

## How I built it

Authentik ships with an MFA validation stage (`default-authentication-mfa-validation`) that's already in the login flow but switched off. Out of the box it lets through any user who has no authenticator. I didn't build a new stage. I changed that one:

- **Not configured action:** from *Continue* to *Force the user to configure an authenticator*
- **Configuration stages:** `default-authenticator-totp-setup`, so enrollment is TOTP only

Then I checked the login flow without changing it: identification (10), password (20), MFA validation (30), login (100). Two validation stages in the same flow would ask users for a code twice.

![The MFA validation stage set to force enrollment, with the TOTP setup stage selected](screenshots/01-mfa-stage-settings.png)
*The stage after my change: users with no authenticator must enroll one, and enrollment uses the TOTP setup stage.*

![The login flow's stage bindings, with MFA validation at order 30](screenshots/02-stage-bindings.png)
*The login flow: identify, password, MFA at order 30, then sign in. One validation stage, not two.*

## The bug I fixed: a group check that did nothing

I wanted MFA only for members of a group, so I wrote an expression policy (`ak_is_group_member(request.user, name="MFA Required Users")`) and bound it to the MFA stage's binding in the login flow. It made no difference: everyone still got the MFA prompt.

The binding already held a policy Authentik ships, which passes for every password login, and the binding's **policy engine mode** was **ANY**. On ANY, one passing policy is enough, so the shipped policy let everyone through to MFA and my group check never counted. I switched the mode to **ALL**, so both policies have to pass and only group members get the MFA stage.

Switching to ALL had a side effect: `akadmin` wasn't in the group, so the admin would have signed in with a password alone. I added it to the group.

## The thing to get right: the admin is gated too

The MFA stage sits in the login flow that every account uses, and `akadmin` is in MFA Required Users, so the admin gets the MFA prompt too. Lockout recovery happens in the admin console, so if the admin loses their authenticator, the recovery path is behind the same gate and there's no way back in from the browser.

So the admin goes first: enroll the admin's authenticator, keep it, and give the admin backup codes before any users are enrolled. The full reasoning is in the [RUNBOOK](RUNBOOK.md).

## Testing

- A test user with no device signed in and was stopped at a QR code. They didn't navigate there; the flow sent them. They scanned it, entered the code, and were signed in.
- On the next login, there was no QR code, only a prompt for the code. A password alone no longer gets the user in.
- The device showed up as **TOTP Authenticator** under the user's Credentials / Tokens > MFA Authenticators in the admin console.
- For lockout recovery, I deleted the device as admin, and the user's next sign-in walked them through enrollment again.

![TOTP enrollment screen with the QR code blurred](screenshots/03-totp-enrollment-qr-blurred.png)
*The TOTP enrollment screen. The QR code is blurred because it encodes the account's secret.*

![The login asking for an authentication code after the password](screenshots/04-totp-prompt-at-login.png)
*A later login: after the password, the user is asked for a code from their authenticator app.*

![Admin view of a user's MFA authenticators, showing a TOTP device and a static token](screenshots/05-admin-mfa-authenticators.png)
*The admin view of the test user's devices: a TOTP Authenticator and backup codes (Static Token). Deleting a device here is the lockout recovery.*

## What I'd change for a real company

- **Verify identity before resetting MFA.** Deleting a device lets whoever has the password enroll a new one. A help desk should call the user back on a number already on file, or get the manager to confirm, before resetting it.
- **Use phishing-resistant methods where possible.** A fake login page can capture a TOTP code and replay it within 30 seconds. NIST SP 800-63B-4 doesn't count OTP codes as phishing-resistant. Security keys and passkeys (WebAuthn) are, but they need HTTPS, which this lab doesn't have.
- **Announce the change first.** Users, the help desk and admins should hear about it before switching it on, so the first QR code isn't a surprise.
- **Run on HTTPS.** The lab runs on plain HTTP; production shouldn't.

## Work samples

After the build, I worked the lab's help desk ticket queue: a request to turn MFA on for everyone overnight, an MFA reset for a new phone, and a user who got in with just a password. My replies, the lab's automated checks, and what I'd do differently are in [Module 2 work samples](work-samples/module-2-work-samples.md).

## How this maps to enterprise IAM platforms

I built this in Authentik. Other platforms use different names for the same ideas. This is a concepts map, not a claim of hands-on experience with each one.

| What I built | Microsoft Entra ID | Okta |
|---|---|---|
| MFA required at sign-in for one group | Conditional Access policy assigned to that group, with the grant control *Require multifactor authentication* | Authentication policy rule scoped to that group that requires MFA |
| Enrollment forced inside the first sign-in | Combined security info registration in interrupt mode | Authenticator enrollment policy |
| TOTP from an authenticator app | Microsoft Authenticator OTP, or third-party software OATH tokens | Okta Verify or Google Authenticator |
| Deleting a lost device so the user enrolls again | Authentication methods > *Require re-register MFA* | Reset the user's authenticators |

SailPoint IdentityIQ has no direct equivalent: it decides who should have access, and challenging for MFA at sign-in is the identity provider's job.
