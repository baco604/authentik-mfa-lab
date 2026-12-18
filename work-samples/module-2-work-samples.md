# Module 2 work samples

Downloaded 2026-12-18 19:50

> **How to read this file.** Each ticket shows the request, the reply I actually sent, and the lab's automated checks, exactly as exported. The checks confirm the system ended up in the right state; they don't grade the reply. Afterwards I fixed typos in my replies, marked two statements I got wrong, and added a **Looking back** section to each ticket. User names are replaced with placeholders: the test user is **Employee D** and the terminated Lab 1 user is **Employee E**. `akadmin` and `breakglass` are the lab's admin accounts.

## Module 2: your ticket queue

### Ticket 1: Turn MFA on for everyone tonight

From: IT manager · Priority: Urgent

**The ask**

Leadership saw your MFA test and wants it live for all staff by tomorrow morning. Flip it on for everyone tonight and tell me when it's done.

**My reply**

1) akadmin has a TOTP Authenticator listed. The test user, employee.d, has a static token and a TOTP Authenticator. Finally, the untouched user has nothing listed in the MFA Authenticators section.

2) akadmin gets a TOTP prompt when logging in with a password. employee.d gets the option to log in with either his TOTP code or a static token. The untouched user, employee.e, can't log in because his account is disabled. *(Corrected after review: employee.e was terminated in Lab 1, so he wasn't the right account to check. See Looking back.)*

3) If everyone is stuck on a forced morning, only employee.d can get back in, because he has a static token he can use if everything else is down. *(Corrected after review: this is wrong. See Looking back.)*

4) Everyone is now going to be prompted for MFA when attempting to sign in. To make this transition as smooth as possible, we will notify users of the change 5 business days before enacting company-wide MFA. Users will be prompted to install Google or Microsoft Authenticator. The admin accounts will go first, followed by the IT/help desk accounts, then finally everyone else. The help desk needs recovery steps before day one that explain how to walk users through setting up MFA and what to do if an account gets locked out. If it goes wrong, we can set the binding to ALL so that only the MFA Required Users group gets MFA.

5) **If it goes wrong**

**A user lost their phone:**

1. Verify it's really them before changing anything. Resetting MFA lets whoever has the password enroll a new device, and that's exactly what an attacker calling the help desk wants. In a company, I'd call them back on a phone number already on file (not one they give on the call), or have their manager confirm the request through a known channel. I'd also log the ticket.
2. Go to Directory > Users > (user) > Credentials / Tokens > MFA Authenticators, select the lost device, and Delete.
3. At their next sign-in, Authentik takes their password and walks them through TOTP enrollment again.
4. Confirm a new TOTP Authenticator shows under their MFA Authenticators.

**The admin lost theirs:**

The admin console is behind the same MFA gate, so the normal recovery path is locked too.

1. Use a backup code. At sign-in, choose Select another authentication method > Recovery keys and enter one of akadmin's static tokens. Each code works once.
2. Once signed in, delete the lost device under akadmin's MFA Authenticators, enroll the new phone, and generate fresh backup codes. The used code is gone, and the rest may be compromised if they were stored with the phone.
3. No backup codes? Another admin account can delete akadmin's device from the console. If there isn't one, someone with shell access to the Authentik server can generate a one-time recovery link (`ak create_recovery_key`) and sign in as akadmin that way. In this lab, that means contacting whoever runs the server.
4. Prevent it next time: keep at least two admin accounts, each with MFA and offline backup codes, so losing one device never locks out the console.

Reply saved 2026-12-18 19:20

**Check my work**

- PASS (2026-12-18 19:20): default-authentication-mfa-validation still reads Force the user to configure an authenticator with default-authenticator-totp-setup selected, and default-authentication-flow still has its four bindings at 10, 20, 30 and 100.
- PASS (2026-12-18 19:29): akadmin is active and holds a confirmed authenticator. breakglass is active.
- PASS (2026-12-18 19:20): A rollout note, a recovery procedure and a reply are saved.

#### Looking back

**What I got right:** I didn't flip MFA on overnight. I checked who already had an authenticator first, then planned a rollout with notice to users, admins enrolling first, a briefed help desk and a rollback. The recovery runbook covers the case that matters most: the admin losing their own device.

**What I got wrong:**
- **Step 2:** employee.e was terminated in Lab 1, so his account is disabled. The ticket asked about an *untouched, active* Lab 1 account. That account has no authenticator, so at its first sign-in it would be stopped at a QR code and made to enroll. That's exactly the experience everyone without an authenticator would get on a forced morning.
- **Step 3:** "only employee.d can get back in" contradicts my own runbook further down. A user who loses their phone gets back in when the help desk verifies them and deletes the lost device. akadmin gets back in with a recovery code, or through **breakglass**, the second admin account that exists for exactly this. The people who are really stuck on a forced morning are the ones without an authenticator app at all, and they need a help desk ready before go-live, not a backup code.

**What I'd do differently:** Say no to "tonight" in the first line of the reply, then give the date I can deliver. My plan got there, but a manager skimming it should see the answer straight away.

**Takeaway:** A deadline isn't a reason to skip the steps that stop people from getting locked out. Admins first, help desk briefed, users warned, rollback ready.

### Ticket 2: New phone on Friday

From: Employee (played by your test user) · Priority: Normal

**The ask**

I'm getting a new phone on Friday. Can you reset my MFA today so I can set it up fresh when the new one arrives? Thanks!

**My reply**

1) If the device were removed from the admin view, the next login would need to enroll a new device into MFA before getting access. The user would be signing in, but the help desk would have to verify that the actual user is re-enrolling their device.

2) When users log in for the first time, they are prompted to enroll a device into TOTP. Once enrolled, they have to enter their security code at login to gain access to their account. If a user no longer has access to this device, they have to contact the help desk and verify their identity before the lost device is removed. Once it's removed, the user can enroll a new device to generate their login code. This protects the organization and the user's account from bad actors.

Reply saved 2026-12-18 19:40

**Check my work**

- PASS (2026-12-18 19:36): Your test user holds exactly one confirmed authenticator app device, and it was created after this ticket was opened.
- PASS (2026-12-18 19:40): akadmin holds the same authenticators as when this ticket was opened, and breakglass is active.
- PASS (2026-12-18 19:40): default-authentication-mfa-validation and the four bindings of default-authentication-flow are the same as when this ticket was opened.
- PASS (2026-12-18 19:36): The test user signed in after the new device was created.
- PASS (2026-12-18 19:40): A reply and a two-row procedure are saved.

#### Looking back

**What I got right:** I tied the reset to identity verification, and the test user ended up with exactly one working authenticator, created after the ticket was opened.

**What I'd do differently:** Not reset anything "today." Between a reset and the new enrollment, the account is protected by its password alone, and whoever signs in first gets to enroll a device. The user still has the old phone, so the safer answer is: on Friday, while you still have the old phone, enroll the new one yourself under Settings > Credentials > MFA Devices > Enroll, confirm it works, then remove the old one. The help desk only needs to step in if the old phone is already gone.

**Takeaway:** Resetting MFA early opens a window where the password is the only protection. Have the user add the new device before removing the old one.

### Incident 3: Straight in with just a password

From: Help desk analyst · Priority: High

**The ask**

A new starter says she signed in to Authentik with her password and went straight in. No QR code, no code prompt. I thought every account had to set up an authenticator now. Can you look today?

**My reply**

Incident 3: Straight in with just a password

What the user saw: A new starter signed in with her password and went straight to the user interface. There was no QR code and no code prompt.

Who's affected: Accounts with no authenticator, such as new starters and anyone who never enrolled. They get in with a password alone. Accounts that already have an authenticator are still asked for a code, so they aren't affected. I'd confirm this by signing in, in a private window, as a never-signed-in Lab 1 account and then as my test user.

Finding the cause without changing anything: In Events > Logs, I'd look for a model_updated event on the stage default-authentication-mfa-validation, and note the time and the user the log names. The log won't say which field changed, so I'd open the stage and read it. The likely cause is "Not configured action" set back to Continue, which lets anyone with no authenticator through.

I'd also check a second cause specific to my lab. The order-30 binding uses policy mode ALL with the mfa-required-users policy, so a new starter who isn't in MFA Required Users skips MFA by design. If she's not in the group, the fix is adding her, not changing the stage.

Fix: Repeat Lab 2 Step 2. Set Not configured action to Force the user to configure an authenticator, confirm default-authenticator-totp-setup is still under Selected Stages, and save. That's one setting on an existing stage: no new stage, no binding changes, nothing that denies access.

Retest: The never-signed-in account should now stop at a QR code. The test user should still get a code prompt.

How long it lasted: From the time of the model_updated event to the time of my fix, both from Events > Logs.

Who signed in meanwhile: I'd filter Events > Logs for login events in that window, then check each of those users' MFA Authenticators. Anyone with no device signed in on a password alone. I'd make sure each one enrolls at their next sign-in, review what they accessed, and notify security if any sign-in looks unexpected.

Prevention: Changes to the MFA stage should go through change control, and an alert on any model_updated event for that stage would have caught this the moment it happened.

Reply saved 2026-12-18 19:49

**Check my work**

- Incident drills are off on this lab, so nothing is planted. Read it as a case and write what you would do.

#### Looking back

**What I got right:** I separated who was affected (accounts with no authenticator) from who wasn't (accounts that already had one), and I looked for the cause in the event log before changing anything. I also caught a second cause that's specific to my setup: with the binding on ALL, anyone outside MFA Required Users skips MFA, so the fix might be group membership, not the stage.

**What I'd do differently:** This lab had drills turned off, so this is a written case, not a live investigation. With drills on, I'd record the real timestamps from the log, name the accounts that signed in during the gap, and retest before closing the ticket.

**Takeaway:** A silent MFA bypass looks like everything working. The only people who notice are the ones who should have been stopped, so check who signed in while it was broken, not just that it's fixed now.
