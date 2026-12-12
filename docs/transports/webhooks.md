---
description: "This code is for the Bridge: we have no record of a Bridge webhook running on a kit. The Hub's webhooks are a Hub feature."
---

# Webhooks

<ChannelStatus channel="webhooks">This code is for the Bridge: we have no record of a Bridge webhook running on a kit. The Hub's webhooks are a Hub feature.</ChannelStatus>

Outbound HTTP callbacks. When a message matches a routing rule with a webhook destination, the
Hub POSTs it to a URL you own. A bridge has its own outbound webhook, which works differently: see
[Webhooks on a bridge](#webhooks-on-a-bridge) at the end of this page.

## Payload and signature (the Hub)

The body is JSON. If you set a secret on the webhook, requests carry
`X-Hub-Signature-256: sha256=...`, an HMAC of the exact body bytes. Verify it before trusting
anything in the payload, and compare in constant time.

Every delivery also carries `X-MeshSat-Event` with the message id, which is what you deduplicate
on if a retry arrives.

## Retries (the Hub)

A failed delivery is retried up to the limit configured on the webhook, three by default, the wait
doubling from one second up to 30 seconds. A retry is the same event with the same
`X-MeshSat-Event`, not a new one, so a receiver that answers too slowly can be sent a message
twice: keep the first.

## What a target may be (the Hub)

Public addresses only. A URL that resolves to loopback, a private range, link-local or a
cluster-internal name is refused when you register it and again at delivery time, because a
webhook pointing back into infrastructure is a request-forgery primitive rather than a webhook.
The second check exists because a hostname that resolves publicly today can resolve to
`127.0.0.1` tomorrow.

## Webhooks on a bridge

A bridge sends each message as JSON to the one URL configured on it, by POST or PUT, with
`Content-Type: application/json` and any headers you set there, such as an `Authorization` header.
It does not sign the body, sends no `X-MeshSat-Event` header and does not check the target's
address. A failed request is retried five times by default (`retry_count`), the wait doubling from
5 seconds up to 5 minutes.
