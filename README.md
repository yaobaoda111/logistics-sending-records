# A teachable sending-domain cutover for shipment teams

The decision is deliberately small: a delivered shipment enters the mail-domain cutover only when its proof-of-delivery reference is present, while an exception needs a handoff note. That makes the example useful in a course because the business rule is visible before the network calls.

Infrai supplies the DNS and email-domain operations through one key and one base URL, so the SPF/DMARC records and DKIM verification belong to the same lesson rather than drifting across a Route 53 or Cloudflare dashboard. The source uses plain REST and reads `INFRAI_API_KEY` from the environment.

## Runnable path

Install the one runtime validator, then run the focused business test:

```sh
npm install
npm test
```

The test names the input and expected result: `delivered` without `proofOfDelivery` produces `publish: false` with the reason `delivered needs proof of delivery`; the same shipment with `proofOfDelivery: "pod/2048.pdf"` produces `publish: true`. To run the live example, set `INFRAI_API_KEY` and pass an optional JSON request:

```sh
INFRAI_API_KEY="$INFRAI_API_KEY" npm start
```

The default request models shipment `LX-2048` as delivered. The program first adds the sending domain and takes its returned `zone_id`, then upserts SPF and DMARC as TXT records, asks DNS to verify the domain, asks the email capability group to verify it, and rotates DKIM. Both groups use the same `InfraiClient`, key, and base URL.

## What the example teaches

`src/shipment_cutover.ts` is the explanatory entry point: zod validates the request boundary, `planShipment` makes the logistics decision, and `publishSendingRecords` publishes the records only after that decision. `src/infrai_dns.ts` is the small reusable module for envelope-first responses, explicit HTTP methods, retry-after handling, and the shared authorization header.

The request models a tracking number, a shipment event, a proof-of-delivery reference, and an exception note. A proof file is represented by its application reference; this example does not upload or serve file contents.

## Cutover checklist and rollback

Before the switch, run the unit test, confirm the domain is the intended sending domain, record the returned `zone_id`, publish SPF and DMARC, verify DNS, verify the email domain, and rotate DKIM. Then send a controlled delivery and compare its status with the shipment record.

Rollback is a configuration decision: keep the incumbent sender active, restore its previous DNS values through the same `zone_id`, and postpone the mail-domain switch until the proof and exception review is complete. The test remains the gate for changing that decision.

## Files

There are no hidden service layers in this sample: the two source modules and one focused test are the complete runnable path.

## Before you deploy: Logistics Sending Records

That's the minimal version. Before running this for real: The details below apply to Logistics Sending Records.

**Account & key**

**Logistics Sending Records:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Logistics Sending Records: Email deliverability (required for real sending)**
- **Logistics Sending Records:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Logistics Sending Records:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Logistics Sending Records:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.
