---
description: "Invite team members to MeshSat Hub, assign access and manage shared fleet resources on team plans."
---

# Your team

Crew and Fleet are team plans. Here is how somebody else gets in.

## Inviting

Open **Settings** and send an invite to their email address. They sign up the normal way and the
invite is matched to the verified address on their MeshSat ID the first time they sign in, which
is why the address has to be the one they will actually use.

### On a Hub you host yourself

How people get in depends on how your Hub signs people in
([Self-hosting](/hub/self-hosting#accounts-instead-of-one-token)):

- **With an OpenID Connect provider**, inviting works as above: the invite waits 14 days and is
  matched to the verified email address at their first sign-in. The Hub sends no invitation mail;
  tell the person yourself that they can sign in.
- **With local accounts** (email and password), use **Users > Invite someone** instead: you enter
  their email address, name, a password of at least 12 characters and a role, and the account
  exists at once. The Hub does not mail the password; pass it on yourself, over a channel you
  trust. An invite by email from Settings is never accepted on such a Hub, because nothing there
  verifies an email address.

## Roles

| Role | Can |
|---|---|
| Viewer | see everything: map, messages, devices, positions |
| Operator | that, plus send messages and manage devices |
| Owner | that, plus billing, invites, API keys, provider accounts and the audit log |

The person who created the account is its first owner. You can have more than one.

Pick the smallest role that lets somebody do their job. An operator can spend your airtime; a
viewer cannot.

## Removing somebody

Revoke an unaccepted invite or remove a user from **Settings**. Their access ends immediately,
and what they did stays in the audit log.
