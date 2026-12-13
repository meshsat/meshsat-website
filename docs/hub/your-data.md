---
description: "Understand MeshSat Hub data storage, retention, export and account deletion, including provider credentials."
---

# Your data

## What the Hub holds

Devices and bridges, message history, positions, routing rules, escalation chains, provider
credentials and an audit log. All of it separated per account: devices, messages, positions,
credentials and audit entries are never shared with another account.

## Where the hosted Hub keeps it

The hosted Hub at hub.meshsat.net runs on servers we rent from Terrahost in Norway. Database
backups are encrypted on those servers before they leave them, stored with Hetzner in Germany,
who cannot read them, and kept for 14 days. Connections to the Hub and its sign-in pass through
edge servers we rent from Gigahost in Norway and iFog in Switzerland, which decrypt a connection
and encrypt it again on its way to the Hub and store nothing. A kit's own link to the Hub passes
whichever edge it reaches still encrypted, the one in the United States included, and is only
opened in Norway. The Hub's website and
sign-in are not served from the United States. We use no hyperscale cloud provider for the Hub.
The [privacy policy](https://meshsat.net/privacy) is the binding text, with who else processes what.

The Hub has no setting that limits sign-in by country or region. If your rules need the data, or
access to it, to stay inside one jurisdiction under your own control,
[host the Hub yourself](/hub/self-hosting): then everything stays on your infrastructure.

## How long it is kept

The Hub has no period after which message history and positions are deleted: they stay until
the account is closed. The audit log is kept for 90 days unless an owner sets another period
under **Settings > Audit retention**.

A bridge's own cleanup, 30 days by default (`MESHSAT_RETENTION_DAYS`), is about the database on
the bridge, not about the Hub.

## Exporting it

`GET /api/tenant/export` returns a ZIP with one JSON file per table. Owner only.

Secrets are deliberately withheld and marked as redacted rather than exported: device keys,
encrypted provider credentials and password hashes. An export you could hand to somebody else is
not a backup worth having.

## Closing the account

`DELETE /api/tenant` closes it. Owner only.

Access stops at once and the data is destroyed after 30 days. Until then the decision is
reversible, which is the point: an account closed by mistake, or in an argument, can be brought
back. After the grace period it is gone and cannot be recovered.

## Audit log

**Audit log** (under Admin) shows security-relevant events as a hash chain, so an entry cannot be altered or
removed without breaking the chain. Owners can verify the chain from the same page.
